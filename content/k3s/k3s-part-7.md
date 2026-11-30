---
date: 2026-11-30T00:00:00Z
draft: false
title: 7. Observability, monitoring, and more!
tags:
- Lab
- Kubernetes
- Monitoring
- Networking
- Grafana
---
A cluster that's spread over three countries, with half of it on free VMs that like to fall over, is only useful if I can tell what's going on. Before I'd rebuilt the lab, my idea of monitoring was "does the website load?". That isn't going to cut it anymore, so this post is about the monitoring stack I ended up with, and the (many) things it caught that I would never have noticed otherwise. It also covers the one thing I couldn't find anywhere off the shelf, a way to see where the traffic inside the cluster goes, so I built it.

> This is **Part 7** of an **X-Part** series, on rebuilding the lab
## The stack
Nothing here is exotic. It's the classic trio, plus a couple of extras:
- Prometheus for metrics
- Loki for logs, shipped by Promtail
- Grafana for dashboards
- node-exporter and kube-state-metrics to feed Prometheus
- Uptime Kuma for "is it actually up", which also powers the public status page at [up.vmd1.dev](https://up.vmd1.dev)
- ntfy for getting alerts on my phone (I wrote about the notification side [here](/guides/notifications-notifications-and-more-notifications))
- podflow, my own per-pod network flow agent, which gets its own section below

All of it is in git and deployed by Flux, like everything else.
## Where it runs
Prometheus, Loki and Grafana are the heaviest things in the cluster, so I pinned them to my home nodes, and soft-prefer the beefier one, `hades-02`. I'd rather not have them on `hades-01`, as that's the control plane and it has enough to do.

The agents are the opposite. `node-exporter` and Promtail run as DaemonSets on every node, including the 1GB edge nodes, so they're limited to tiny resource requests. Promtail, for example, is capped at 80MB.
## Keeping it small
Every node I've got is either a Pi or has a tiny disk, so the main design goal was to not store more than I needed to.
### Metrics
Prometheus keeps 30 days, capped at 36GB, scraping every 30 seconds. I originally had it at 15 seconds, but the API server on `hades-01` was spending noticeable CPU on being scraped.

The biggest saving was dropping the histogram buckets from the API server and etcd. They were about 63,000 of 196,000 series and nothing I have ever built a dashboard on. The `_count` and `_sum` for each are still kept, so I get averages, just not percentiles.
### Logs
Promtail doesn't ship every log. Almost nothing needs to be in Loki, so it only forwards two things:
- Traefik's access logs
- Network flow logs from my own agent, podflow (more on that below)

Everything else, I can look at with `kubectl logs` if I need it. Loki keeps 30 days.
### Knowing where requests come from
This one's my favourite. Traefik access logs include the client IP, which isn't much use on its own. Requests that arrive through Cloudflare carry a country header, but requests that come direct, e.g. from the geo-DNS in [part 3](/k3s/k3s-part-3/), don't.

So I wrote a small Traefik plugin that looks up the IP in MaxMind's GeoLite2 Country database, and adds the result as a header, only when Cloudflare hasn't already. Promtail then turns that into two Loki labels:

```
ClientCountry         = DE
ClientCountrySource   = cloudflare | geoip | none
```

Now I can do things like:

```
{container_name="traefik", ClientCountry="DE"}
```

and see exactly who is poking at what, and from where. The `Source` label is there so I can tell how trustworthy each one is.

> The database lives on the node and is kept up to date by the same updater from the DNS post. The plugin re-reads it when it changes, but do remember that **Traefik plugins don't reload when you change their source**. You need to restart the pods, or you'll be debugging code that isn't running.
## Authentication
Grafana's behind my SSO. It signs in through Authelia with OIDC, and the role comes from the user's groups:

| Group | Grafana role |
| :--- | :--- |
| `grafana-admin` | Admin |
| `grafana-editor` | Editor |
| `grafana-viewer` | Viewer |

If you're in none of those, you don't get in. The password login form is hidden completely. If Authelia is ever down, there's a break-glass: remove one environment variable and redeploy, then use the local admin account.

Grafana itself stores its state in my Postgres cluster (CloudNativePG) instead of SQLite, so any dashboard edit survives a pod restart or move. This turned out to matter, as you'll see.
## Things it caught
The real value of all this is the things it showed me. A few highlights.
### The node that was starving
Prometheus showed `hades-01` swapping, with a load of 28 on a Raspberry Pi. It's the control plane, and k3s alone was using about 1.8GB which nothing had budgeted for. Allocatable memory was equal to capacity, so Kubernetes happily scheduled pods into memory that k3s itself needed.

The fix was to reserve memory for the control plane, and to move a few things away. Authelia, for example, now runs a single replica on `hades-02` because logins that landed on the thrashing node would just stall.
### The 504s that weren't the app's fault
For a while, Grafana dashboards would randomly return a 504. It turned out that Traefik had a global 15 second timeout for a backend to start responding, and Prometheus, when busy, took longer than that to answer a big query. My retry middleware then made it worse, by sending the same slow query again.

First I gave Grafana its own timeout and removed the retries. Then I realised the global timeout was the real problem, and removed it. Traefik's default is no limit, and routes that need a limit set their own.
### Probes that kill healthy pods
The edge nodes sometimes stall for a few seconds under memory pressure (see the last post), and Traefik's liveness probe would fail during it. Kubernetes would then helpfully restart Traefik, which made things worse. At one point Traefik had restarted 58 times on one node.

The fix was to make the probes tolerate a stall, so a brief freeze isn't treated as death. Redis's operator probes had the same problem and got the same treatment.
### The upgrade that went wrong
Not everything is the node's fault. Upgrading the Redis operator from 0.25 to 0.27 broke things, and the dashboards were how I could see what was going on while I recovered. I wrote up the whole thing in the repo afterwards, because I'm absolutely going to do it again otherwise.
## Dashboards
I started with the usual community dashboards (node details, Longhorn, CNPG Postgres, Prometheus itself) and added my own for Traefik, built around the Loki logs. They're all provisioned from git so that they come back after a rebuild. If I edit one in the UI, the change is lost on the next deploy, which is annoying, but forces me to commit it.

![The cluster overview dashboard in Grafana, showing node health, CPU, memory and network graphs](https://cdn.848226.xyz/v1/blog/media/posts/k3s-part-7/grafana-cluster-overview.webp)

## Alerts
Uptime Kuma checks the public services, and publishes the status page. When something fails, it sends a notification to ntfy, which is self-hosted and pushed to my phone. Topics have access control, so a service can write to its own alert topic and nothing else.

I don't have any Prometheus alert rules, so everything that alerts comes from Uptime Kuma. That's something I'd like to fix.

![The public status page, showing the website, ingress and infrastructure checks all operational](https://cdn.848226.xyz/v1/blog/media/posts/k3s-part-7/status-page.webp)
## Seeing inside the cluster: podflow
Prometheus can tell me how much CPU a pod is using. Loki can tell me what a pod printed. What neither can tell me is who a pod is talking to, and how much. Which pod is sending 2GB a day to a server in a country I don't recognise? Which service is hammering the database? Where's all the bandwidth on my home connection going?

My router has a page for this. It lists every device on the LAN, with how much each has downloaded and uploaded, and what for. I wanted exactly that, but for pods.

> Think of it as a router's "traffic by device" page, where the devices are pods.
### What I looked at first
Cilium with Hubble is the obvious answer, and it's very good. But it means replacing the CNI, and I'm running flannel over Tailscale, on 1GB nodes, in a cluster that's live. I had little to gain from the rest of what Cilium does, and a lot of risk. The same went for most other things I looked at: the agents were too heavy for a node with ~400MB to spare.

So I decided to build my own, small enough for the smallest nodes, and I called it podflow.
### The idea: read conntrack
Every connection that passes through a Linux machine with netfilter is tracked in the conntrack table, which already knows the source, destination, ports, and, if you enable it, how many bytes went each way. Kubernetes' networking depends on it, so it's always there, and it's cheap to read.

So the agent is a DaemonSet, one pod per node on the host network. It reads the node's conntrack table over netlink, works out which pod each end of the connection belongs to, and produces two things:
- Prometheus metrics: bytes in and out per pod, broken down by application and category
- JSON flow lines on stdout, which Promtail ships to Loki: one when a flow ends, and one per minute for flows that are still moving data

The agent is written in Go, because it has to fit in a very small memory budget (on the smallest nodes I set a target of under 64MB).
#### Working out who is who
A flow is just a pair of IP addresses, so the agent has to put names to them. It keeps a small cache, straight from the Kubernetes API (watch, no client library, because the library costs memory), of every pod, Service and node. For each end of a flow, it checks:
- Is it a pod IP? Then I know the pod, namespace and workload
- Is it a Service IP? Then, in conntrack, the reply tells me the real backend that answered
- Is it a node? Host-network pods share the node's IP, so they show up as the node
- Anything else is tagged as `tailnet`, `lan` or `external`

For external addresses, it looks up the country and the network owner, using the same MaxMind databases the geo-DNS uses (the country database, and an ASN one, which tells me an address belongs to "Cloudflare" or "Google" or "Backblaze").

It also sniffs DNS responses off the wire (with a BPF filter, so only port 53 ever reaches userspace) and builds an IP-to-hostname map. So a flow to some random address becomes a flow to `s3.eu-central-003.backblazeb2.com`.
#### Classifying traffic
Then, a list of ordered rules turns each flow into an application and a category. A rule can match on protocol, port, hostname suffix, the ASN owner or namespace. For example, "UDP 41641 is Tailscale", "port 5432 is Postgres", "hostname ends in `backblazeb2.com` is Backblaze, category Storage".

To be clear, it isn't deep packet inspection. It's educated guesswork based on ports and names, but it's good enough that I can see at a glance that, say, most of a pod's traffic is the database.
### Things that went wrong (or nearly did)
#### Conntrack events get dropped
My first design leaned on conntrack's event stream: a message when a flow is created, and when it's destroyed. Then I measured it. On my busiest node, with ~35 new flows a second, the kernel dropped events when the socket buffer filled up. 17 of them in 10 minutes, with the default buffer.

So events are only used to make flow-close lines timely. The truth is a full dump of the table every 30 seconds, which is where the byte counts come from. If a flow vanishes from a dump without an event, it's closed from its last known counters. The socket buffer is also bigger, and there's a counter for drops so I can see if it's happening.
#### The counters are off by default
Byte counts and timestamps in conntrack are disabled by default, in the kernel. A privileged init container sets the two sysctls (`nf_conntrack_acct` and `nf_conntrack_timestamp`), so it's all in git, and comes back after a node rebuild.
#### Counting everything twice
A flow between two pods on different nodes exists in the conntrack table on both nodes. So I needed rules about who counts what:
- Per-pod byte counts only come from entries where that pod is local, so each pod is counted once, on its own node
- A flow log line is written only by the node hosting the source. If the source is outside the cluster, the destination's node writes it
- The overlay itself (flannel's vxlan between nodes, and WireGuard) is in the metrics, but not in the logs, because it just duplicates all the pod traffic
#### Too many log lines
The first estimate of logs was alarming. About 1.4 million flows a day on the busiest node, and over half of them carried less than 1KB. Most of that is DNS, health probes and the overlay.

So short flows (under 1KB, and all DNS and ICMP) are aggregated every minute into a single line with a count. Together with leaving out the overlay, that removes more than half the lines.
#### Labels that vanished
This was a fun one. My metrics had labels called `namespace`, `pod` and `app`, which looked perfectly reasonable, but my Prometheus scrape job copies the scraped pod's own labels onto every series, which shadowed mine. The agent's own pod is labelled `app=podflow`, so every series said it was from podflow. The labels are now named `ns`, `pod_name` and `workload`, which no pod uses.
#### Memory
I've learned to leave plenty of room. After the first deployment, podflow was OOM-killed at 96MB, and the limit is now 192MB. Even at that, it's far smaller than anything off the shelf would have been.
### The tailnet bit
My nodes are also Tailscale exit nodes. When I'm on a coffee shop wifi and send all my traffic through a node, what the cluster sees is the Tailscale proxy pod's traffic, after NAT. All of my devices would look like one pod.

To fix this, the agent can optionally find the Tailscale proxy pods on its node, enter each pod's network namespace, and read the conntrack table there, where the source is still my laptop's `100.x` address. The device's name comes from asking the pod's own `tailscaled` over its local socket, so there's no API key or OAuth client involved, and nothing to expire.

I did this in the same process, rather than as a second DaemonSet. On 1GB nodes, every extra pod (the container shim, the pause container, its own caches) is enough to tip a node into thrashing. Nodes without any Tailscale pods pay nothing for it.

It adds metrics like `podflow_tailnet_bytes_total{device, exit_node, ...}`, so I can see which of my devices are using an exit node, how much, and where to.

The limit: traffic between two tailnet devices that never goes through a proxy pod in my cluster is invisible. I'm fine with that.
### The podflow dashboards
All of this is only worth it if I can see it. There are six Grafana dashboards, in a `podflow` folder, which link to each other:

| Dashboard | What it shows |
| :--- | :--- |
| Pod Traffic | A table of every pod with its rates and 24h/7d/30d totals. Click one to see more |
| Pod Detail | One pod: throughput, applications, categories, peers and recent connections |
| Traffic Categories | Volume and rate by category and application, over any window |
| Active Flows | The top 50 flows by rate, right now |
| Connection History | Recently closed flows, with filters |
| Tailnet Devices | Which devices use my exit nodes, how much, and where to |

They're generated by a script, rather than exported from the UI, because a dashboard's JSON is not something I want to edit by hand. If I want a change, I edit the script and run it again.
#### Long windows
One more lesson. A 30-day range query over per-pod byte counters means tens of millions of samples, and Prometheus does not like that. So there are recording rules, which pre-compute 5-minute and 1-hour increases, and the long-window panels use those. The catch is that they only exist from the day the rules were deployed, and the newest few minutes of a window aren't there until the next evaluation.

Loki also needed a limit raised (`max_query_series` to 5000) for the Active Flows table.
### Storage
Storage was something I set up-front: Prometheus and Loki together had a budget of 70GB, with a retention of at most 30 days. The flow metrics are a few thousand series, about 2.5% of what Prometheus had, and I made room by dropping the unused API server histograms, as mentioned earlier.
### What it's found
Here's the last 7 days, for the whole cluster:
- About 2.6TB of traffic in total, counted at every pod's sending and receiving end (so traffic between two pods is counted twice). That's a lot more than I'd have guessed
- 45% of it is Prometheus scraping metrics. My monitoring stack is the noisiest thing in the cluster, at around 1.2TB a week
- The Kubernetes API is 17% and etcd is 11% (the control plane talking to itself), and Longhorn's iSCSI storage traffic is 9%
- Actual web traffic is only about 4%
- Only about 47GB left the cluster for the outside world, and 68% of it went to a single country, the Netherlands. France, India and the UK share most of the rest
- Traffic through my Tailscale exit nodes was around 70MB for the week, because I barely use them

The first thing I learned was that the thing watching my cluster is the biggest talker in it, which I would never have guessed without this.

![The Traffic Categories dashboard in podflow, showing volume and rate by category and a table of applications](https://cdn.848226.xyz/v1/blog/media/posts/k3s-part-7/podflow-traffic-categories.webp)
## What's next
That's the lab, for now! Everything I run is in git and deployed by Flux, and the code for my agents and controllers is in my homelab repo. There's plenty left on the list, such as running the node agent on my home servers too and removing even more from the edge image, but that's for another post.
