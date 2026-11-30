---
date: 2026-09-02T00:00:00Z
draft: false
title: 4. Hardening my cluster, tier by tier
tags:
- Lab
- Kubernetes
- Security
---
Recently, I ran an audit on the things I had exposed to the internet. Nothing was on fire, but the list was longer than I'd like: Vaultwarden's admin page was reachable by anyone in the UK, the FastAPI docs of one of my apps were public, PowerDNS would happily tell you its exact version, and a file browser in Home Assistant was running with authentication switched off (albeit behind Authelia). 

The more worrying finding wasn't any single item though. It was that inside the cluster, nothing stopped any pod from doing anything. Every pod could talk to every other pod, run as root, mount the host's filesystem, or ask for cluster-admin. One bad container and it's game over.

And why now? Well, I had read the write-up regarding the attack on Hugging Face, and realised that a lot of these attack vectors existed in my very own cluster.

> So I set myself a goal: default-deny networking and admission policies, built on Kubernetes built-ins only, everything in git, and nothing tied to a node name or IP.

> This is **Part 4** of an **X-Part** series, on rebuilding the lab
## The rules I set myself
Before touching anything, I wrote down some principles, because I knew I'd be touching 39 namespaces and I didn't want to maintain 39 special cases:
1. Select by label, never by name. A new app should get the right policy just by being labelled.
2. No literal IPs in policies. The only addresses allowed are ranges that belong to the cluster, not to a node, and they live in one file.
3. Exemptions are granted by namespace, in git, never by a label on the pod. If a pod could exempt itself, any workload author could bypass the policy.
4. A broken policy must never hold up an app. Nothing depends on the policy layer in Flux.
5. No new controllers. Just what Kubernetes and k3s already ship.
## Tiers
The foundation of everything is a single label on every namespace: `vmd1.dev/tier`.

| Tier     | What's in it                                                                                   |
| :------- | :--------------------------------------------------------------------------------------------- |
| `system` | The things that need to be powerful: kube-system, Flux, Longhorn, Tailscale, Traefik, PowerDNS |
| `infra`  | Shared services: cert-manager, the databases, auth, monitoring, the registry                   |
| `app`    | Everything else: Vaultwarden, Matrix, Jellyfin, Home Assistant, and so on                      |

Policies then say "this applies to `app`" or "this applies to `app` and `infra`", rather than naming namespaces. Namespaces themselves live in one file in git (and each is marked so Flux never prunes it, because deleting a namespace deletes everything in it).

Each namespace also gets the built-in Pod Security Admission labels. Every namespace warns and audits at the `restricted` level, and the `app` tier enforces `baseline`.
## Admission policies
Next up are `ValidatingAdmissionPolicy` objects. They're built into Kubernetes since 1.30, and mean I don't need to run a separate policy engine like Kyverno or Gatekeeper on a cluster that has little RAM to spare.

I ended up with nine:

| Policy           | Rule                                                                                                 |
| :--------------- | :--------------------------------------------------------------------------------------------------- |
| baseline         | No privileged pods, host networking/PID/IPC, added capabilities or unsafe sysctls                    |
| app-hardening    | Run as non-root, no privilege escalation, read-only root filesystem, a seccomp profile, no `:latest` |
| service-accounts | Don't mount the API token unless the account is annotated as needing it                              |
| rbac             | `cluster-admin` bindings only for subjects on an allow-list, and no wildcard verbs                   |
| storage          | hostPath only under an allow-listed prefix, and PVCs have to name a StorageClass                     |
| metadata         | Apps carry a name and owner label                                                                    |
| namespace-tier   | A namespace without a tier is rejected                                                               |
| resource-limits  | CPU and memory limits are set                                                                        |

Here's the shape of one, simplified:

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: app-hardening
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: ["apps"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["deployments", "statefulsets", "daemonsets"]
  validations:
    - expression: "object.spec.template.spec.containers.all(c, has(c.securityContext) && c.securityContext.readOnlyRootFilesystem == true)"
      message: "containers must set readOnlyRootFilesystem"
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: app-hardening
spec:
  policyName: app-hardening
  validationActions: ["Warn", "Audit"]
  matchResources:
    namespaceSelector:
      matchLabels:
        vmd1.dev/tier: app
```

`validationActions` started as `Warn` and `Audit`, which means nothing was blocked, but every violation showed up as a warning on `kubectl apply` and in the API audit log. That gave me a list of everything I'd get wrong before I could break anything.
### Exemptions
Not everything can comply. Home Assistant needs host networking to discover devices, for example. For those, a namespace can carry a label like `policy.vmd1.dev/allow-host-network=true`, set in the namespaces file in git. The policy checks the namespace's labels, so a pod can't exempt itself.
### Flipping to Deny
I let it run in Warn for a while, and then did a dry run before the flip. I took every running workload in the `app` and `infra` tiers (93 of them), every CronJob and every object Flux renders, and sent them all through the policies again. Three workloads failed:
- Home Assistant and Collabora needed a seccomp profile, which was one line each
- One of my apps had an init container that ran as root

Once those were fixed, eight policies were switched to `[Deny, Audit]`. `resource-limits` is staying at `Warn` on purpose, because a missing limit is something I want to know about, not something that should stop me deploying at 2am.

There was one gotcha. The `rbac` policy initially rejected Flux's own ClusterRole, and k3s's Helm controller, and Longhorn's support bundle bindings. Vendor-installed things can't always meet your own rules, so the policy now has a short allow-list for those.
## Resource quotas
While I was labelling things by tier anyway, every `app` and `infra` namespace also got a `ResourceQuota` and `LimitRange`. I sized them by looking at the 95th percentile of actual usage, plus some headroom, so nothing got evicted on day one. An app that needs more just gets a one-line patch.
## NetworkPolicies
This is the part I'd been putting off, because it's the part that breaks things. k3s ships kube-router, which enforces NetworkPolicy out of the box, so I didn't need to install a CNI.

Rather than writing one per app, I built a few reusable components that each app pulls in with one line:
- `netpol-baseline`: default-deny for ingress and egress, with allows for DNS, ingress from Traefik, and scraping from Prometheus
- `netpol-egress-public`: for internet-facing apps. Egress to the internet is allowed, except to private ranges, the tailnet and link-local addresses. That blocks the cloud metadata endpoint and the whole LAN, using ranges rather than individual IPs
- `netpol-db-client`: namespaces labelled as database clients can reach Postgres and Redis, and the database namespaces only accept traffic from namespaces with that label. Adding a new client is adding a label, not editing a policy
- `netpol-egress-any`: for things whose job is to reach anything, like Uptime Kuma, which has to probe every service, or the monitoring stack

Adding a new app is now: add a namespace with a tier, add the baseline component to its kustomization, and patch in the app's port. No shared policy is touched.
### The thing that tripped me up: Traefik
Traefik runs with host networking, so I assumed traffic from it would arrive from a node's Tailscale address. It doesn't. Flannel carries the traffic into the pod network, so the source is the node's flannel address (or the bridge address on the same node), which is inside the pod CIDR, and not a Tailscale address.

My first draft allowed the tailnet range and would have cut every app off from Traefik. The fix was to allow the pod CIDR, on the app's port only. It's not as tight as per-node rules, but it's better than nothing.
### The first rollout
I should also admit that the first rollout went badly. I enrolled the first batch of namespaces and, soon after, my 1GB edge nodes started stalling, one of them hard-resetting itself about every hour. I reverted all of it, and... the stalling carried on.

So the NetworkPolicies weren't the cause. What was going on was a story I'll tell in a later post: tiny nodes thrashing the page cache, a reboot controller resetting them mid-burst, and a log shipper that re-read every log from scratch after every boot because it kept its position file in a tmpfs. I fixed those (and, eventually, replaced the whole OS, which is a later post of its own), and then re-enrolled the namespaces in batches, five of them in total, after capturing each app's real traffic first.

> Lesson: when you change something and a flaky thing gets worse, you will blame the thing you changed. Check, and revert, and check again.

The end result is 168 NetworkPolicies across the cluster. Some namespaces are intentionally left out: the databases (for now), Traefik, PowerDNS, Home Assistant, kube-system, Tailscale and monitoring. Each has a reason written down, usually that it's host-networked or its traffic is too varied to describe yet.
## Tailscale ACLs
The last layer is the tailnet itself. Originally, the cluster nodes could reach each other on every port, which is convenient, but not great. I replaced that with explicit ports: the Kubernetes API, etcd, kubelet and flannel's port, plus whatever the traffic inventory said was actually used.

The ACL has tests, so a change that would lock me out of something (or in my case, break split DNS for everybody else) fails in CI instead of in production.
## What's next
Inside the cluster is sorted for now, but some of my services still shouldn't be reachable from the internet at all, however good their login page is. Next up: making services tailnet-only with a single line, using split DNS.
