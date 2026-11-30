---
date: 2026-11-09T00:00:00Z
draft: false
title: 5. Tailnet-only services and split DNS
tags:
- Lab
- Networking
- Tailscale
- DNS
---
Some of the things I self-host are fine to have on the internet. A blog, a status page, a password manager that sits behind 2FA. Others really aren't: admin dashboards, anything with a view of my whole cluster, and the management pages for my own infrastructure. For a long time, those were "protected" by being behind a login page, which is fine until it isn't.

> What I wanted: add **one line** to a service's config, and it's only reachable if you're on my tailnet. No firewall rule, no DNS record, no VPN client config per service.

This is how that works, and it turned out to need a bit more than I thought.

> This is **Part 5** of an **X-Part** series, on rebuilding the lab
## The easy half: a Traefik middleware
If the client is on my tailnet, then the connection arrives at Traefik from a `100.x` address. So the easy part is a middleware that only lets those through:

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: tailnet-allowlist
  namespace: traefik
spec:
  ipAllowList:
    sourceRange:
      - 100.64.0.0/10        # Tailscale's CGNAT range
      - fd7a:115c:a1e0::/48  # and its IPv6 one
    rejectStatusCode: 418
```

Traefik's `ipAllowList` looks at the TCP peer, not `X-Forwarded-For`, so it can't be spoofed by a request header. Anyone else gets rejected.

Did you spot the `418`? It's a trick. I wanted refused clients to see a nice, branded 403 page, but I can't just swap out every 403, because some of my apps (Matrix, the registry, Nextcloud) send their own 403s with JSON that clients rely on. So the allow-list rejects with 418 instead, and no app of mine ever sends a 418. A second middleware catches only 418, fetches a page from my error-pages service, and rewrites the status back to 403:

```yaml
spec:
  errors:
    status: ["418"]
    statusRewrites:
      "418": 403
    query: "/403.html"
    service:
      name: error-pages
      port: pages
```

The two get chained into one middleware, `tailnet-only`. To make a service private, you add it to the route:

```yaml
middlewares:
  - name: tailnet-only
    namespace: traefik
```

That's the whole interface.
## The hard half: how does the request arrive from a tailnet address?
Here's the catch. My domains are public. If I'm on my tailnet and open `admin.example.com`, my laptop asks DNS, gets the public address of an ingress node, and sends the request over the normal internet. Traefik sees my home IP, not a `100.x` address, and says no.

For the middleware to work, the request has to go through Tailscale, which means DNS has to give tailnet clients a different answer than everyone else. Same name, two answers.
## Split DNS with shadow zones
Tailscale has a feature for this, called split DNS: you tell it "for these domains, ask these nameservers", and clients on the tailnet do exactly that. The nameservers are PowerDNS, running on my ingress nodes, which I'd already set up for GeoDNS in [part 3](/k3s/k3s-part-3/).

What they serve to the tailnet is a shadow zone: a copy of each of my public zones, with one difference. Every record that points at my ingress is replaced with a record that looks at who is asking:

```
app.vmd1.dev.  60  IN  LUA  CNAME "view({
    {{'100.64.0.0/10', 'fd7a:115c:a1e0::/48'}, {'ts.ingress.vmd1.dev.'}},
    {{'0.0.0.0/0', '::/0'}, {'ingress.vmd1.dev.'}}
})"
```

PowerDNS's `view()` function picks the first group whose network contains the source of the question. If the question comes from a tailnet address, the answer is `ts.ingress.vmd1.dev`, which resolves to the tailnet IPs of my two home nodes. Anyone else, the original target.

Everything else in the zone (MX, TXT, SRV, the GitHub Pages CNAMEs) is copied through unchanged, so tailnet clients lose nothing.

`ts.ingress.vmd1.dev` is itself health-checked, so if a home node dies, it drops out of the answer within a health-check interval.
### Nobody edits the shadow zones
There's a fair amount of bookkeeping in this, and I didn't want to do it by hand. My public DNS is managed with DNSControl, from git. A small renderer reads those same files and generates the shadow zone for each one, and a CI check fails if the committed output is stale. So the flow is:
1. Edit a DNS record in git
2. Run `node dns/shadow/render.js` and commit the output (CI fails otherwise)
3. The change reaches the nameservers about a minute later

The renderer also has a "fail closed" lint. If a record points at the ingress and the renderer doesn't know how to rewrite it, it refuses to render, rather than silently leaving it as a public-only answer.

Obviously, it didn't immediately work.
## What didn't work?
### Don't let the nodes use it
The cluster's own nodes are on the tailnet too. If they accepted Tailscale's DNS, every pod (through CoreDNS) would get the tailnet answers as well, and things would route in loops. All of them run with `tailscale set --accept-dns=false`, and cert-manager's self-check is hardwired to use 1.1.1.1 and 8.8.8.8.
### Most specific zone wins
`ingress.vmd1.dev` and `ts.ingress.vmd1.dev` are served as their own zones. If they fell through to the `vmd1.dev` shadow zone's wildcard, the answer would point at itself and loop. So those names are carved out of it.
### Your browser might ignore all of it
Browsers with their own "secure DNS" (DoH) setting bypass the system resolver, and so bypass split DNS completely. They then reach a tailnet-only service as a public client, and get the 403 page, which is confusing when you're sitting on the tailnet. Turn that setting off, or set it to use the system resolver.
### Everyone needs to be allowed to reach the nameservers
Split DNS is tailnet-wide, and the DNS queries travel over the tailnet. So every member's devices need permission in the ACL to reach the nameservers on port 53, and the nodes themselves on 80 and 443, otherwise a name resolves to a tailnet IP they're not allowed to connect to. That's one grant in my ACL file.

I also made a mistake early on: I tested with my own account, which can reach everything, and didn't notice for a while that nobody else could connect. (I know, not *best* practise.)
### Setting it up
Split DNS isn't part of the ACL policy file, it's a separate tailnet setting. The admin console only takes one IP per entry, so I wrote a script that sets all of them through the API. It checks every nameserver answers before it changes anything, and has a `--remove` to undo it. I used it on one domain first, as a canary.
## `ts.int`: names for everything on the tailnet
Once DNS was in my own hands, I got greedy. Remembering `100.x` addresses is miserable, and MagicDNS names are only available on the client, so I made a public zone, `ts.int.vmd1.dev`, with a name for every device:
- `<name>.dev.ts.int.vmd1.dev` for any device on the tailnet
- `<name>.lab.ts.int.vmd1.dev` for the cluster's nodes
- `<name>.srv.ts.int.vmd1.dev` for Tailscale Services, like my kubectl proxy

They resolve publicly, to addresses that don't route unless you're on the tailnet. (That's not a leak: knowing a private address is useless without access.)

Nobody maintains it. A small job takes the node addresses from Kubernetes, and another pulls the device list from the Tailscale API, and every 30 seconds, the zone is rebuilt from both. Rename a device in the admin console, and its DNS name changes within a couple of minutes. If the Tailscale API fails, the last known list is kept, and an empty list is never published.
## LAN names, from anywhere
There's one more trick in there. My home router knows the names of everything on my LAN (`printer.lan`, `nas.lan`). A small CoreDNS, pinned to my home nodes and published on the tailnet, rewrites `<name>.dev.lan.int.vmd1.dev` to `<name>.lan`, asks the router, and rewrites the answer back. With one more split DNS entry, I can use my home LAN's names from anywhere. If the subnet router is advertising the home range, they're even reachable.
## kubectl over Tailscale
I used to reach the Kubernetes API by its direct address. It's now behind a Tailscale operator `ProxyGroup`, two replicas pinned to my home nodes and advertised as a Tailscale Service. It impersonates whoever calls it, and the ACL attaches a Kubernetes group to anyone in my admin group, which is bound to cluster-admin. So there's no kubeconfig credential to leak, and access is controlled in one place:

```bash
tailscale configure kubeconfig https://<the service name>
```

The direct address still works as a break-glass if the operator is down.
## The result
Making a service private is now this, in its route:

```yaml
middlewares:
  - name: tailnet-only
    namespace: traefik
```

and removing the line makes it public again. No DNS change, ever.

From the tailnet, `dig admin.example.com` returns `ts.ingress.vmd1.dev` and a couple of `100.x` addresses, and the page loads. From anywhere else, the same name resolves to Cloudflare, and Traefik shows a polite, branded 403.

The things that weren't designed for the open internet now aren't on it.

![The branded 403 page shown to clients that aren't on the tailnet](https://cdn.848226.xyz/v1/blog/media/posts/k3s-part-5/branded-403.webp)

## What's next
Next up is the machines all of this runs on. A few of my nodes are free 1GB cloud VMs that like to fall over, so I stopped patching them and replaced their operating system with an image of my own.
