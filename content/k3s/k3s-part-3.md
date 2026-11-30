---
date: 2026-08-22T00:00:00Z
draft: false
title: 3. Optimising routing to cluster services
tags:
- Lab
- Networking
- DNS
- Kubernetes
---
Now that I had a basic cluster, it was time to improve external access. Right now, I just had static A records pointing to a couple nodes. However, this had absolutely no redundancy, as it was up to the client which node to use. As well as this, internal service routing was just being handled by Traefik's Round Robin routing, meaning it was being sent to a random server, which could be in a different continent, drastically increasing response time!

> This is **Part 3** of an **X-Part** series, on rebuilding the lab

To solve this, I will be using two mechanisms:
- GeoDNS
- Zone-based routing in Kubernetes
## The problem
Here's what a request looked like before any of this. Someone in Mumbai types in one of my domains, and gets back whichever of my ingress IPs their resolver happened to pick. If that happened to be the one in France, fine, it's a bit slow but it works. If that node had fallen over, they'd just get a timeout, as DNS has no idea it's dead.

Then, once the request landed on a node, Traefik would look at every pod behind the service and pick one. It doesn't care where that pod lives. So a request that landed in India could be sent to a pod in the UK, over the tailnet, and then all the way back again.
## GeoDNS
The idea is simple. Instead of handing out a fixed list of IPs, my own nameservers look at where the question came from and answer with the closest node that is actually up.

For this, I'm using PowerDNS, running on the ingress nodes themselves. My main zone, `vmd1.dev`, is still on Cloudflare, but one subdomain is carved out and delegated to my own nameservers: `ingress.vmd1.dev`. Everything else that I want to be geo-steered is just a CNAME to it.

```
app.vmd1.dev.      CNAME   ingress.vmd1.dev.
ingress.vmd1.dev.  NS      ns1.vmd1.dev. ... ns4.vmd1.dev.
```

### Closest, and alive
The record for `ingress.vmd1.dev` itself is a LUA record, which PowerDNS evaluates on every query:

```
ingress.vmd1.dev.  60  IN  LUA  A "ifurlup('https://vmd1.dev/health',
    { {'<hera-01>', '<hera-02>', '<ares-01>', '<ares-02>'}, {'<hades-01>', '<hades-02>'} },
    {timeout=3, selector='pickclosest'})"
```

There's a few things going on here:
- `ifurlup` actually fetches the health URL from every address in the list, and drops the ones that don't answer
- `pickclosest` then picks, out of whatever is left, the one geographically closest to the client, using the MaxMind GeoLite2 City database
- The list is nested, so the cloud nodes come first and the nodes at home are only used as a backup if every cloud node is down

TTL is 60 seconds, so if something dies, clients are moved off it within a minute or so.

I don't write these by hand. A small job reads the labels on my nodes (`node.vmd1.dev/public-ip` and the topology zone) and generates the whole zone, including a record per zone, e.g. `fr-marseille-cloud.ingress.vmd1.dev`, and one A record per node. Adding a node to the DNS rotation is just labelling it.
### Keeping the database fresh
GeoIP databases go stale, and when I first set this up PowerDNS was happily using a 4 month old copy. It now gets its database from a small DaemonSet that runs on every node, checks MaxMind a couple of times a day and swaps the file in atomically. PowerDNS notices the file changed and reloads itself.

Trust me, you want that "atomically" part. If you mount a single file into a pod and something replaces it by renaming a new one over the top, your pod keeps looking at the old, deleted one. Mount the directory instead.
### Picking the nameservers
If the nameservers go down, nothing resolves, so this needed a bit more thought than "use the first four nodes". The rule I settled on is at least one nameserver per region, and within a region, the node that has spent the least time NotReady. I pulled a week of `kube_node_status_condition` data out of Prometheus and ranked the nodes.

I later swapped some around to cut latency for UK and EU resolvers - as I myself am based in the UK. 
### A hidden primary
Originally, every edge node served the same zone from a ConfigMap, which worked but wasn't very flexible. I wanted one place to write records, with everything else just copying it. So now there's a hidden primary (never listed in any NS record), running as a regular pod at home, and storing every zone in a database on my CloudNativePG cluster. The ingress nodes are all secondaries, pulling zones from it by AXFR.

The primary is written to by small sync jobs, never by hand:
- one writes the records for my zones from git
- one writes `ingress.vmd1.dev` from the node labels
- one writes my tailnet device names (more on that in a later post!)

I originally wanted to use NOTIFY so changes propagated instantly, but it turns out PowerDNS refuses NOTIFYs that come from an address that isn't the configured primary, and a pod's address is not the address of the Service in front of it. Instead, I just set the SOA refresh and retry to 30 seconds. A change reaches every node in about a minute, which is fast enough for me.

If the primary dies, or the database does, the secondaries just carry on answering from their copy. Nothing public breaks, edits just stop propagating until it's back.
### Some housekeeping
While I was in there, I also added CAA records so only Let's Encrypt can issue certificates for my domains, and made the NS and SOA records for `ingress.vmd1.dev` actually match what the parent zone says. 
## Zone-based routing
DNS gets the client to the right node, but then the request needs to find a pod. By default, Traefik, being a good ingress controller, looks up every pod endpoint of a service and balances over all of them. That completely bypasses whatever the Kubernetes Service would have done.
### Labelling the nodes
Every node has a region and a zone label:

```yaml
topology.kubernetes.io/region: france
topology.kubernetes.io/zone: fr-marseille-cloud
```

Since I had these labels already (they're also what drives the DNS records above), all I needed was to make use of them.
### Two small changes
First, tell Traefik to route to the ClusterIP of the service, rather than to the individual pods, with `nativeLB: true` on the route. This hands the decision back to kube-proxy.

Second, tell the Service to prefer endpoints that are close to the caller:

```yaml
spec:
  # Prefer endpoints in the caller's zone; fall back to any endpoint if none is local.
  trafficDistribution: PreferClose
```

(For my DNS resolver, I used `PreferSameNode`, which is stricter, but still fails over if there isn't a healthy pod left in the zone.)

That's it. Requests that land on a node in India now go to a pod in India, if there is one, and only cross a region when there isn't.
## Results
To get some numbers, I measured from my laptop in the UK, hitting each edge node's health endpoint directly, eight times each:

| Node | Region | TCP connect | TLS handshake done | First byte |
| :--- | :--- | :--- | :--- | :--- |
| hera-02 | France | 41ms | 88ms | 129ms |
| hera-01 | France | 41ms | 89ms | 136ms |
| ares-02 | India | 157ms | 326ms | 483ms |
| ares-01 | India | 170ms | 363ms | 532ms |

With plain round robin, I'd get each node a quarter of the time, so an average first byte of about 320ms. With GeoDNS, the answer for me is a node in France, so it's about 130ms. A client in Mumbai sees it the other way around, as the nodes in India are the closest to them.

The in-cluster half is harder to benchmark cleanly, as it depends on which pod answers. What it changes is that a request that lands in France is answered by a pod in France, if there is one, instead of a random pod on the other side of the world.
## What's next
At this point, traffic gets to the closest healthy node, and stays close once it's inside. The next thing I needed was to make sure nothing in the cluster could do more than it should, so up next: hardening it, tier by tier.
