---
date: 2026-11-24T00:00:00Z
draft: false
title: 6. Keeping free Oracle VMs alive
tags:
- Lab
- Kubernetes
- Linux
- Oracle Cloud
---
My ingress nodes are Oracle Cloud's Always Free `VM.Standard.E2.1.Micro` instances. That's 1/8th of a CPU and 954MB of RAM. For free, that's great, but it's also not much to run k3s, Tailscale, Traefik, PowerDNS and a bunch of monitoring on. This is the story of how I kept them alive, and then got so fed up that I replaced the operating system entirely.

> This is **Part 6** of an **X-Part** series, on rebuilding the lab
## Why they die
With 954MB and no swap, there's very little room for mistakes. Each node sat at about 55% memory use before anything happened, so any burst, say a rolling restart or a big image pull, pushed it into page-cache thrashing. When that happens, Linux evicts the pages of the binaries it's currently running, reads them back from disk, evicts them again, and the node just stops responding. Kubelet misses its heartbeats and the node goes NotReady.

The second problem was CPU steal. These VMs share a host with other tenants, and at 1/8th of a core, the hypervisor will happily take your time away. I had one node (`zeus-01`) which went into a reboot loop (36 reboots in 14 days). After a lot of digging, the only difference from its identical twin was the Oracle Cloud Agent snap, using ~20% of a CPU on a VM that has 12.5% of one. I removed it by hand, and things got much better, but not perfect.
## oci-reboot: the big red button
Before I could fix the root cause, I needed the nodes to heal themselves, because I'm not going to log in at 3am to press reset. So I wrote a small controller, `oci-reboot`.

It's pretty simple:
- Every 15 seconds, it looks at every node with the label `node.vmd1.dev/oci-reboot=true`
- If a node has been NotReady for longer than a threshold, it finds the matching instance in Oracle Cloud (by matching the node name to the instance display name, which becomes important later)
- It sends a hard `RESET` through the OCI API, then leaves that node alone for a cooldown, so it can't reboot-loop a node that's still booting

```python
compute_client.instance_action(instance_id=instance_id, action="RESET")
```

This worked, but it has an ugly side effect. A hard reset is the same as pulling the power cord, and my nodes were running Ubuntu with apt. Resets in the middle of an `apt` run left `dpkg` in a broken state on five of the six nodes. The healing mechanism was slowly breaking the thing it healed.
## OK, let's go crazy
At this point, I had a list of things that I wanted from an OS for these machines:
- Tiny. Idle RAM matters more than anything else
- Can't be broken by a power cut
- Updates that either work, or roll back by themselves
- No SSH. It's pointless
- Configured declaratively

I looked at a few things. Talos Linux was the obvious inspiration, but needs more RAM than I have. Alpine is small, but I didn't want to deal with musl surprises on a node I can't log in to. In the end I went with Debian 13, stripped right down, and built with a tool I'd never used before.

The result is [edge-node-image](https://github.com/vmd1/edge-node-image), which I'm going to walk through now.
## Building it with mkosi
[mkosi](https://github.com/systemd/mkosi) builds OS images from a config file. You tell it the distribution, the packages, and what the disk should look like, and it spits out a bootable disk image. The core of mine looks like this:

```ini
[Distribution]
Distribution=debian
Release=trixie

[Content]
Bootable=yes
UnifiedKernelImages=yes
Bootloader=systemd-boot
KernelCommandLine=ro net.ifnames=0 biosdevname=0 transparent_hugepage=never audit=0
RootPassword=hashed:!
```

A few of those are worth explaining:
- `RootPassword=hashed:!` locks the root account entirely
- `UnifiedKernelImages` bundles the kernel, initrd and command line into one signed-able `.efi` file. The command line is baked in, so it can't drift
- `net.ifnames=0` gives me `eth0` instead of `ens3`, so config doesn't depend on a PCI slot
- `transparent_hugepage=never` because on 954MB, a single huge page allocation can stall the machine

There's also no cloud-init, no snapd, no unattended-upgrades and no sshd. To save space, all locales, docs and man pages are removed, and a finalise script strips every kernel module that a VM like this doesn't need (sound, GPUs, USB, wifi, most network cards, exotic filesystems), shrinking the module tree from 102MB to 29MB.

It's built inside a privileged Docker container on my Mac, so I don't need a Linux box to do it. 
### What's actually on it
Once all that's removed, what's left is the stuff a node needs:
- k3s and Tailscale, which live on a writable partition and upgrade in place
- zram swap, 480MB of compressed RAM. 
- systemd-oomd, which watches memory pressure and kills the offender in seconds, instead of the kernel taking minutes to figure it out while the node is frozen
- Reserved memory for the system and kubelet, and eviction thresholds that kick in before things get desperate
- Limits on the Go heap (`GOMEMLIMIT`) for tailscaled, k3s and my own agent
- A journald cap of 64MB
## The disk layout
The disk is a GPT with six partitions:

| Partition | Size | What |
| :--- | :--- | :--- |
| ESP | 1GB | systemd-boot and the kernel images |
| root A | 2GB | The OS, read-only |
| root A verity | 256MB | dm-verity hash tree for root A |
| root B | 2GB | Empty, until an update is written to it |
| root B verity | 256MB | Same, for B |
| `/var` | the rest | Writable. k3s, kubelet, containerd, logs, Tailscale state |

The OS itself is a read-only ext4 filesystem protected by dm-verity. That means every block that is read from it is checked against a hash tree, and the root hash of that tree is on the kernel command line. If a single bit of the OS is changed, the read fails. It also means the root hash is what chooses which slot to boot, so the kernel and the OS can never be mismatched.

Everything that's machine-specific (the node's identity, the k3s config, Tailscale state) is generated on first boot and lives on `/var`. On first boot, a small unit also grows `/var` to fill whatever size of disk Oracle gave me.
## Updates that can't break the node
With an A/B layout, updates are easy to reason about. The OS is running from slot A, so an update only ever writes to slot B. If the power goes out halfway through the download, slot A is untouched and the node carries on as if nothing happened.

This is handled by `systemd-sysupdate`. Releases are published as a rolling GitHub release, and a node follows a channel, `stable` or `candidate`, rather than "latest". Each release is:
- the kernel image
- the root and verity partitions, xz-compressed (xz and not zstd, as the sysupdate version in Debian 13 can't decompress zstd)
- a `SHA256SUMS` file, and a detached signature of it

Nodes will only accept a `SHA256SUMS` signed by my release key, whose public half is baked into the image.
### Boot counting
When a new slot is first booted, it is on probation. systemd-boot counts the boot attempts, and a health check has to mark the slot as good before the counter runs out. The check is simple: Tailscale is up, `noded` (more on that in a second) is answering, and k3s says the node is Ready. If it's not, the node reboots itself, and the boot counter running out means it falls back to the old slot.

I tested this by building deliberately broken images (there's a `bad` build profile just for this) and watching the VM fall back to the previous slot, and by corrupting a slot and checking it still booted. This was much more fun than I'd expected.
## No SSH?
Yes, really. There's no sshd, no Tailscale SSH, and the root password is locked. The only way in is `noded`, a small Go agent that listens on the node's Tailscale address and nowhere else.

It's a gRPC server, and it's deliberately boring. There's no "run this command" call, and no shell. It only offers typed operations: status, logs for an allowlist of units, stage an update, reboot, switch slot, and a few read-only inspection calls. Who's allowed to call what is decided by asking Tailscale who the peer is, and checking their tags against a role. I don't have to manage certificates, as the tailnet ACLs are the trust root.

The client is `nodectl`, which is also built into my own CLI as `vmd1 node`:

```
$ nodectl status hera-01
image:     0.3.0-rc1
slot:      edge-node_0.3.0-rc1.efi (good)
memory:    512 MiB available
pressure:  mem 0.0  io 0.0
units:     tailscaled active, k3s-agent active, noded active
```

And to update a node:

```
$ nodectl --yes update hera-01
```

That stages the new image on the inactive slot, cordons and drains the node, reboots it, waits for it to be Ready on the new version, and uncordons it. `nodectl rollout` does that for every node, one at a time.

For anything else, I use `kubectl debug node/<name>` to run a busybox pod on the node, and delete it afterwards.
### Config from the cluster
Later on I wanted the nodes to be configurable from git like everything else, so `noded` also pulls an `EdgeNodeConfig` custom resource from the cluster. It describes things like the registry mirror, the update channel, host firewall rules and which callers get which role. Changes can be tried first and are only kept if the node stays healthy, and updates now have health gates, so a rollout stops if a node doesn't come back.

That also meant I could get rid of the SSH step in my port controller. It used to log in to every node to open ports in iptables, and I replaced the whole idea with a `FirewallRule` resource. The firewall itself is now nftables, written by `noded`, with Oracle's security list still on the outside.
## Testing it
You really don't want to find out your update path is broken by bricking a real node, so I built a lot of tests around the VM:
- Boot, update, and boot again, with a damaged slot
- Join a (fake) cluster and bring up Tailscale
- A memory hog, to check that oomd actually kills things
- The x86 version of all of it, run on a remote machine with KVM

The first round was on an arm64 VM on my Mac, with hardware acceleration, which is fast to iterate on. The thing that's specific to Oracle's x86 micro shape is tested separately, and then finally on the nodes themselves.
## Rolling it out
Oracle doesn't let me import custom images on the free tier (the quota is zero), so I couldn't just boot my image. Instead, I swap the boot volume of the same instance, because the public IP is ephemeral and I definitely don't want to lose it. The procedure for each node is:
1. Pause `oci-reboot` for the node, so it doesn't "heal" it halfway through
2. Back up the boot volume, in case I need to roll back
3. Clone the boot volume, and attach the clone to the running instance as a data disk
4. Drain the node, stop k3s, and write the compressed image straight onto the clone, throttled so SSH survives on 1GB of RAM
5. Check the checksum of what was written. If it doesn't match, stop
6. Detach, stop the instance, swap the boot volume, and set the metadata (the Tailscale key and k3s token, which are never baked in the image)
7. Start the instance, and the first boot unit joins Tailscale and the cluster by itself

It takes about 40 minutes per node, with the node out of service for about 25. The first node was done on October 29, and the other five the next day. Since then I've only ever updated them with `nodectl`.

Some things I learned along the way:
- Everything on the node has to be provisioned from the instance metadata before it starts, or first boot has nothing to join with
- Match the node name to the OCI instance display name, or `oci-reboot` can't find it. Yes, that's why I mentioned it earlier
- Keep the Node object in Kubernetes. A kubelet can't set its own taints or `node-role` labels, so deleting the Node loses them
- Flux strips annotations set by `kubectl annotate` on managed Nodes, so the image sets its version annotation with its own field manager
- When my Mac's Tailscale was down, it looked exactly like a node stall. Check `tailscale status` before resetting anything
## Results
I pulled the numbers out of Prometheus, and they're a bit more honest than I'd have liked.

Before the image, each edge node used 513-575MB of its 954MB (53-60%) when idle, and one of them was resetting itself 36 times in 14 days.

Averaged over the week to the 24th of November, the four nodes have 290-340MB of RAM available (the lowest it dipped was about 240MB), and over the last 25 days each node rebooted between 2 and 5 times. That includes the reboots for my own planned updates, so it's a long way from 36 in a fortnight.

Two of the four spend very little time stalled. `hera-02` and `hera-01` averaged under 1% memory pressure and about 1% IO pressure.

> The other two, `ares-01` and `ares-02`, are rougher, with memory pressure around 4-7% and IO pressure around 5-9%. Their CPU steal averages 10% and 16% over the week, against 3% and 8% on the others. Same image, same pods, noisy neighbours. The fault domain trick that fixed it once might be worth trying again.

So it's not perfect. Bursts of CPU steal from noisy neighbours still happen, and no OS can fix that, but now when it does, the nodes recover on their own and a stall no longer leaves the system in a broken state.

This week I've also retired the two UK cloud nodes, so I'm down to four of them, and the whole thing is still ticking along.

## What's next
Everything that I plan to do for this image next is in a roadmap, which is heavily inspired by Talos. It includes things like running `noded` on my Pi and home server as well, and removing even more from the image (no bash, no perl, no dpkg, no setuid binaries). But that's for another day. Next up is making the cluster observable, so I know when these things are misbehaving without having to look.
