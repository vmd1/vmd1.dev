---
date: 2026-08-18T00:00:00Z
draft: false
title: 2. GitOps with Flux, Renovate, DNSControl and Tailscale
tags:
  - Lab
  - Kubernetes
  - GitOps
  - Flux
  - Renovate
---
One of the goals I set in the last post was that as much as possible should be configured via manifests, stored in git. I want to be able to lose the entire cluster, point a fresh one at my repo, and have everything come back. I also don't want to `kubectl apply` things by hand and slowly forget what I've changed.

> This is **Part 2** of an **X-Part** series, on rebuilding the lab

This post is about how that all works: Flux, which applies what's in git, Renovate, which keeps it all up to date, and the CI that stops me breaking things before they're merged. Everything in the later posts assumes this, so it's worth getting out of the way first.
## The idea
GitOps is just a fancy name for a simple rule: git is the source of truth, and something inside the cluster makes reality match it. If I want to change something, I open a pull request. If I want to know what's running, I read the repo. If I `kubectl edit` something by hand, it gets quietly reverted a few minutes later.

The "something inside the cluster" for me is [Flux](https://fluxcd.io/). It runs in the cluster, watches a branch of my repo, and applies what it finds there.
## One repo for everything
It's a single repository, and it's not just Kubernetes manifests:

| Path | What |
| :--- | :--- |
| `kubernetes/` | Every manifest, plus the Flux definitions |
| `dns/` | My DNS records, managed with DNSControl |
| `tailscale/` | The tailnet's access policy, with tests |
| `controllers/` | The source for my in-cluster controllers, built into images by CI |
| `secrets/` | Operator secrets (SSH keys, API keys), but only in encrypted form |
| `docs/` | Runbooks, plans, and a per-file inventory of every manifest |

Every directory has a README that explains what's in it. It sounds like overkill, but it's the only way I can remember why something is the way it is six months later.
## Flux
Flux is bootstrapped once, and from then on it manages itself, including its own upgrades. The bootstrap creates a `GitRepository` (my repo, the `main` branch) and a root `Kustomization` that points at a directory called `kubernetes/clusters/vmd1`. In that directory is one more `Kustomization` for every layer of the cluster.
### Layers
A Flux `Kustomization` says "apply what's in this path, and keep it applied". Mine look like this:

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: edge
  namespace: flux-system
spec:
  dependsOn:
    - name: operators
  interval: 10m0s
  path: ./kubernetes/resources/edge
  prune: true
  wait: true
  timeout: 5m0s
  sourceRef:
    kind: GitRepository
    name: flux-system
  decryption:
    provider: sops
    secretRef:
      name: sops-age
```

A few of those fields matter a lot:
- `dependsOn` is the ordering. A layer doesn't start until the layers it depends on are healthy
- `wait: true` means "healthy" is real: Flux waits for the resources to actually become ready, not just for them to be applied
- `prune: true` means that if I delete something from git, Flux deletes it from the cluster
- `decryption` is how my secrets work, which I'll come back to

Put together, the layers form a chain:

```
node-labels ─┐
namespaces ──► crds ──► operators ──┬──► vpn, oci, proxy, auth, platform,
                                    │    observability, home, media, personal, projects
                                    └──► edge
```

- `node-labels` and `namespaces` come first. They're the foundation: every node's labels, and every namespace
- `crds` installs the custom resource definitions, so that later layers can create things like database clusters
- `operators` installs the operators and charts the rest of the cluster builds on: cert-manager, the Postgres operator, Longhorn, Redis, Traefik
- Then every purpose group (VPN, auth, media, monitoring and so on) is applied in parallel, and each depends on `operators` and nothing else

That last point is deliberate. When I first set this up, I had three big layers (`infrastructure`, `applications` and `nodes`), and a single broken manifest in the middle one would stop everything after it from reconciling. A typo in my media server config would block a fix to my auth stack. Splitting it into groups that only depend on the operators means one broken app only breaks its own group.

I resisted the temptation to add more dependencies, too. It would be neat if the apps depended on the auth group, for example, but then an auth problem would block fixes to every app, and that's exactly when I'd need to push one. The links between groups (Traefik middlewares, the SSO forward-auth, the registry) are resolved when a request is made, so they don't need to be dependencies at all.

Two layers are special:
- `edge` holds everything that runs on the tiny edge nodes. Nothing depends on it, so a NotReady edge node marks `edge` as not ready, and nothing else
- `policies` is the same: nothing depends on it, so a broken policy can never block an app
### Helm, without Flux's Helm
I don't use Flux's `HelmRelease`. Instead, charts are installed with k3s's built-in `HelmChart` resource, which is just another manifest that Flux applies, and k3s's own Helm controller does the install:

```yaml
apiVersion: helm.cattle.io/v1
kind: HelmChart
metadata:
  name: traefik
  namespace: kube-system
spec:
  repo: https://traefik.github.io/charts
  chart: traefik
  version: 41.7.1
  valuesContent: |-
    ...
```

It means that everything in the repo, whether it's a chart or a plain Deployment, is the same kind of thing: a manifest. (It also made life slightly harder for Renovate, as you'll see.)
## Secrets
You can't put passwords in git. Or rather, you can, if they're encrypted, and that's what [SOPS](https://github.com/getsops/sops) with [age](https://github.com/FiloSottile/age) does.
- Any file named `secrets.sops.yaml` is encrypted, but only the values. The keys, names and structure stay readable, so a diff still tells me what changed
- The encryption config lives in `.sops.yaml` in the repo root, with the public keys that can decrypt
- Flux has the private key, as a secret in the cluster called `sops-age`, and every `Kustomization` above has the `decryption` block, so Flux decrypts as it applies
- There's a helper script to apply secrets by hand for bootstrapping, with `--dry-run`, `--diff` and `--apply`

Operator secrets, like the SSH keys for my servers, API keys for Oracle Cloud and Tailscale auth keys, are in the same repo, but sealed under a separate vault key. That means a new laptop needs exactly one thing, the vault key from my password manager, and one command (`secrets/vault.sh unseal`) puts everything back in place. Without that key, nothing in the repo can be read, which is the point.
## Making changes
Every change, however small, is a pull request. A typical one goes like this:
1. Branch, edit manifests
2. Open a PR, and CI posts comments showing exactly what will change
3. Merge
4. Flux notices the new commit, and applies it, layer by layer
### What CI does
I wrote a few workflows, so that I find out about mistakes on the PR, rather than in production:
- Kustomize diff: renders every manifest on the base and the branch, and posts the difference as a comment. I can see exactly which Deployments or ConfigMaps will change, as the cluster sees them
- DNS preview: runs `dnscontrol preview` and posts the DNS changes. Merging applies them to Cloudflare
- Tailscale ACL preview: validates the policy against the live tailnet without applying it, and runs the ACL's tests. A change that would lock me out fails here
- Policy check: makes sure every namespace has a tier and that no policy has a literal IP in it (I'll explain in the hardening post)
- Pinned dependencies: fails if any image, Dockerfile base, GitHub Action or Helm chart isn't pinned (more on this below)
- Controller images: builds the images for my own controllers and pushes them to the registry

There's also a nightly vulnerability scan. It takes every pinned image in the repo, scans each with Trivy for high and critical CVEs that have a fix available, and opens an issue if it finds anything.
## Pinning everything
Every container image in the repo is pinned to a digest, not a tag:

```yaml
image: ghcr.io/example/app:1.2.3@sha256:4f1c...
```

A tag can be moved to point at something else. A digest can't. It means that what's running is exactly what I reviewed, and that a compromised upstream tag can't sneak into my cluster on the next pod restart. The same goes for Dockerfile base images, Helm charts and GitHub Actions (pinned to a full commit SHA). The CI check I mentioned fails the PR if anything isn't pinned.

Of course, pinning everything means nothing ever updates. Which is where Renovate comes in.
## Renovate
[Renovate](https://docs.renovatebot.com/) is a bot that watches the repo for anything with a version, and opens a PR to update it, including the digest. I have a lot of things pinned, so doing that by hand isn't an option.
### Teaching it about my setup
Renovate understands Kubernetes manifests and Dockerfiles out of the box, but not my `HelmChart` resources. For that, I added custom matchers: a regex that finds `repo`, `chart` and `version` inside a `HelmChart`, and tells Renovate to look it up as a Helm chart. Another one finds images that are pinned inside a Helm chart's `valuesContent`. Flux's own Renovate support is turned off, since I don't use `HelmRelease`.
### Rules that keep it sane
The defaults would flood me with PRs, so I tuned it:
- Weekly: PRs are only created before 6am on Mondays
- Wait a few days: nothing is updated until it's been released for at least 3 days (7 for Helm charts), so that I'm not the first to find out a release is broken
- Automerge the boring stuff: minor, patch and digest updates merge by themselves once CI passes
- Majors are opt-in: a major version bump doesn't create a PR at all, it appears on the Dependency Dashboard and I tick a box if I want it
- Databases never auto-major: for the stateful things (Redis, Mongo, CouchDB), major upgrades are disabled completely, because data formats change
- Security fixes skip the queue: vulnerability alerts ignore the schedule and the wait, and are merged right away
- Group related updates: the monitoring stack and the Matrix bridges each arrive as one PR
### Holds, with reasons
The part I find most useful is the "hold" rules. When an update breaks something, I pin the version in `renovate.json` with a comment saying why, so that Renovate doesn't propose it again, and so that I'll remember in six months:

```json
{
  "description": "HOLD at 0.25.x: redis-operator 0.27.0 broke the existing RedisReplication/RedisSentinel group (split into three masters, all data lost). Needs a staged test in a scratch namespace before trying again.",
  "matchPackageNames": ["redis-operator"],
  "matchDatasources": ["helm"],
  "allowedVersions": "<0.26.0"
}
```

That one is real. A Redis operator update, which Renovate dutifully proposed, split my Redis group into three masters and lost the data on it. There's another for `kube-vip`, which crash-loops on newer versions. Both are held until I've tested them properly.
## DNS with DNSControl
My DNS records used to live in Cloudflare's dashboard, which is the opposite of everything above: click around, change something, forget. Now they're in git, using [DNSControl](https://dnscontrol.org/).

DNSControl is a tool where you describe your zones in JavaScript, and it works out the difference between that and what the provider has. My setup is one small config file, plus one file per domain:

```js
// dnsconfig.js
var REG_NONE = NewRegistrar("none");
var CF = NewDnsProvider("cloudflare");

require("./macros/mail.js");
require("./domains/vmd1.dev.js");
require("./domains/kmnet.uk.js");
// ...
```

```js
// domains/vmd1.dev.js
D("vmd1.dev", REG_NONE, DnsProvider(CF),
  IGNORE("_acme-challenge.**"),
  IGNORE("home.d-ingress"),

  // Apex ALIAS: Cloudflare flattens it, since a CNAME cannot sit at the apex
  ALIAS("@", "ingress.vmd1.dev.", CF_PROXY_ON),

  CNAME("gossip", "ingress.vmd1.dev.", CF_PROXY_ON),
  CNAME("dns", "ingress.vmd1.dev.", CF_PROXY_OFF),
);
```

A few details that matter:
- `IGNORE` is for records that something else manages. cert-manager creates and deletes `_acme-challenge` records for my certificates, and a small controller keeps a record pointing at my home IP up to date as it changes. Without `IGNORE`, DNSControl would helpfully delete them
- `CF_PROXY_ON` and `CF_PROXY_OFF` decide whether a record goes through Cloudflare's proxy. Anything that needs my own geo-DNS, or a protocol Cloudflare can't carry (like DNS over TLS), is off
- Macros hold the repetitive stuff, like the mail records, so a new domain is a few lines
- The Cloudflare credentials are SOPS-encrypted like every other secret, and CI decrypts them on the fly
### The workflow
It's the same as everything else:
1. I edit a record in a PR
2. CI runs `dnscontrol check`, then `dnscontrol preview`, and posts the exact changes as a comment. I can see "this will create one CNAME and change one TTL" before anything happens
3. I merge, and a second workflow runs `dnscontrol push` and updates Cloudflare

The push workflow is serialised, so two merges can't fight over the same zone.
### Where it stops
DNSControl only talks to the DNS provider, not the registrar. My nameserver glue records (the IP addresses of `ns1` to `ns4`, which my own PowerDNS servers answer from) live at the registrar, and have to be changed by hand when a nameserver moves. It's the one DNS change that isn't in git, so it's written in the DNS README as a manual step, rather than being something I'd have to remember.

The same files also feed my own nameservers. A small renderer reads the DNSControl config and generates the zones for the tailnet-only DNS I'll get to later, and CI fails if the generated output is stale. So there's still only one place to edit a record.
## The tailnet as code
The last piece is Tailscale. The tailnet's access rules are a single policy file, `policy.hujson`, which says who can reach what. I treat it like any other manifest: it's in git, it's changed by PR, and I never edit it in the admin console.
### The model
The rules follow a few simple principles:
- People are groups, e.g. `group:admin` and `group:family`
- Machines are tags that say what the machine is: `tag:k3s` for cluster nodes, `tag:servers` for hand-managed servers, `tag:network` for the router, and so on. Personal laptops and phones stay untagged, belonging to their owners
- Every grant names a service and its ports. Nothing is "allow everything". Access is default-deny and one-way, so if the cluster needs to talk back to something, that direction is written out too

A (simplified) grant looks like this:

```jsonc
"grants": [
  {
    // Members can reach the cluster's web and DNS ports, and nothing else
    "src": ["autogroup:member"],
    "dst": ["tag:k3s"],
    "ip":  ["53", "80", "443"],
  },
],
```

The cluster nodes can only reach each other on an explicit list of ports, such as the Kubernetes API, etcd, kubelet and flannel. Not "everything".
### Tests
My favourite part of the file is the `tests` block. It's a list of assertions about the policy itself:

```jsonc
"tests": [
  {
    "src":    "autogroup:member",
    "accept": ["tag:k3s:443"],
    "deny":   ["tag:k3s:6443", "tag:k3s:22", "tag:k3s:10250"],
  },
],
```

That says "a normal member can reach the web port, but not the Kubernetes API, SSH or the kubelet". If I make an edit that breaks it, the save is rejected. Every time I tighten the rules, I add a test for the new denial.
### Applying it
Two workflows, using Tailscale's own `gitops-acl-action`:
- On a PR: runs the tests against the live tailnet without applying anything. A policy that would lock me out fails here
- On merge: runs the tests again, and then applies the policy

The action authenticates with an OAuth client that has exactly one scope, to edit the policy file. It can't do anything else on the tailnet.
### What's not in the file
Not everything about a tailnet is in the policy. Split DNS is a separate tailnet setting, and my OAuth client deliberately can't change it, so I wrote a script to set it through the API, which I run by hand. It checks that every nameserver answers before it changes anything, and has an option to roll it back.
## Everything else in git
A couple more things follow the same pattern:
- The cluster's controllers are built into container images by CI in the same repo, and pulled by digest like everything else
- A redacted copy of the manifests is mirrored to a public repository after every merge, with anything that looks sensitive excluded: encrypted secrets, certain routes, keys and generated DNS files
## Things that bit me
A few of these ended up as notes in my memory, so I don't make the same mistake twice.
### Hand-set annotations get stripped
To make Flux ignore an object, you can add the annotation `kustomize.toolkit.fluxcd.io/prune: disabled`. When I first tried to do it with `kubectl annotate`, Flux removed it from 89 of 113 objects on its next apply. Flux owns the fields it applies, and anything not in git is fair game. Only annotations declared in git survive.

The same bit me when I adopted the node labels. The first apply removed labels I'd set by hand, including the public IP that my DNS zone is built from, which briefly left it with only my home address. 
### Moving objects between layers
When I split my three big layers into the groups above, I couldn't just move the files. Deleting a Kustomization with `prune: true` deletes everything it created. The sequence that worked was:
1. A PR that sets `prune: false` on the layers being removed
2. A PR that deletes those layers (which orphans their objects rather than deleting them) and creates the new ones. A brand new Kustomization starts with an empty inventory, so it adopts the objects safely
3. A PR that turns `prune: true` back on

I checked that the rendered object set (229 objects) was identical before and after.
### Namespaces are never pruned
Every namespace is in git, but each carries `prune: disabled`, because removing a namespace's manifest from git would delete the namespace, and everything inside it, including the volumes.
## What's next
With the cluster, git, and a way to deploy to it sorted, it's time to make it faster. The next post is about getting traffic to the closest healthy node, with GeoDNS, and keeping it close once it's inside.
