---
date: 2026-12-08T00:00:00Z
draft: false
title: "Getting Root on My ISP's Router (Adtran 854-v6)"
---
My ISP provided router is pretty powerful, unlike the typically underpowered hardware ISPs usually use. So I decided to stick with it. However, it was a bit locked down, and I wanted to be able to create custom firewall rules/zoning, and more. After a bit of digging, I managed to get a lot more than I initially expected...

> I reported this to Adtran before writing any of this up, and held off publishing until their advisory went out. The bug is tracked as [CVE-2026-132192](https://www.cve.org/CVERecord?id=CVE-2026-132192).
## Unlocking some hidden settings
SSH to the router is blocked by default - there's a firewall rule for it on both the LAN side and the WAN side. I wanted SSH access, and it turns out you don't need anything special to get it: being logged into the web UI as `admin` gave me enough access to set it up.

On my router, there is a page in the Web UI which allows you to configure MQTT. It was a bit vague, and I was initially unsure as to the purpose of this. However, after some research, I found it was commonly used by ISPs to configure and manage routers. My router didn't have it configured using MQTT, so there was no harm in trying to enable it and connect it to my MQTT broker. Soon enough, it started reporting telemetry back, and I realised this was a TR-369 interface for managing it - a standardised protocol, which is well documented. This allowed me to gain a lot of control over the router. 

The first thing I spotted, was that a lot of firewall rules used internally had this attribute on it - `juci_hide` (more on this later). However, one rule stuck out. Typically, most routers have SSH enabled, even if you don't have credentials to connect. But the router immediately dropped any connection attempt I made to port 22. This made me a bit suspicious - perhaps it's a firewall rule instead - and I was right. A firewall rule was set to drop all traffic to port 22 of the router on the LAN. I used MQTT to disable this, however I later learned there's a much easier way to do this. 

Once this was done, you could connect to the router using SSH with your logins for the WebUI. However, this only drops you into a restricted, custom shell called `clish`. 

I did this through MQTT, but the same settings are exposed over the `ubus`/JUCI RPC the UI itself calls (the subject of the next section). The firewall rule is just another `ubus` object; removing it is a single RPC call, scriptable without ever touching the admin page or pointing anything at a broker at all.

This is separate from the command-injection bug below, not really a classic vulnerability but it's been included in my report to Adtran alongside the headline bug.
## The ubus API
My router is an Adtran 854-v6, running SmartOS 26.3.4.1, handed to me by my ISP. Like most ISP-supplied routers, it ships with a cut-down admin CLI (`clish`) instead of a real shell, and a web UI backed by `ubus` over a WebSocket (the same API the admin panel itself uses, called JUCI) - the same API I used above to rewrite the firewall rule.

`ubus` isn't just for diagnostics and MQTT settings; it's the single interface behind essentially the whole admin UI. Wi-Fi SSIDs and passwords, port forwarding and NAT rules, the firewall itself, DHCP leases and static reservations, VPN config, firmware upgrades, a full reboot; each of these is its own `ubus` object with its own set of RPC methods, all reachable over the same authenticated WebSocket the web UI uses. There's no separate permission tier between "view a setting" and "run a diagnostic" or "push a firmware update": if the web UI can show it to you or let you change it, it's because some `ubus` call does the actual work, and that call is just as reachable directly, authenticated as the same `admin` session, as it is through a button in the page.

Some objects and methods don't even show up as buttons in the UI at all, but that's not the same as being blocked. They're just marked with a `juci_hide` attribute, which tells JUCI not to render a control for them. Crucially, it's only a display hint for the frontend, not an access check on the backend. If you call the method directly over the same WebSocket, it runs exactly as if there were a button for it; nothing on the router side is checking that attribute before executing the request.

One of the things you can do from the web UI is run a ping or traceroute to a host of your choosing, for troubleshooting. That's backed by two `ubus` objects, `/juci/diagnostics` and `/juci/smartrg.diagnostics`, with `ping` and `traceroute` methods that take a `host` argument. Based on the output the `ping` method returned, I assumed that it likely just passes the host into the shell, prefixed with the `ping` command.
## Finding the gap
The obvious things are filtered. `;`, `&&`, `|`, backticks, `$()` in `host` all just come back with empty output, no injection, so whoever wrote this had command injection in mind.

What they didn't filter was a literal newline inside the string. A newline is just as good a command separator to a shell as `;` is, and nothing between the user and the shell call ever strips or rejects one. Called directly over the same WebSocket API the admin panel uses, authenticated as `admin`:

```
object: /juci/diagnostics
method: ping
args:   {"host": "1.1.1.1\nid"}
```

The response comes back with the normal ping output, followed by:

```
uid=0(root) gid=0(root)
```

So, command injection. But it gets better (worse): the `admin` account the web UI runs as is already UID 0. `/etc/passwd` has it as `admin:x:0:0:admin:/var:/usr/bin/clish` — the only thing standing between "logged into the web UI" and "root" is the restricted `clish` shell sitting in that last field.
## Getting a shell
One injected command later, that stopped being true:

```
host: "1.1.1.1\nsed -i 's#admin:x:0:0:admin:/var:/usr/bin/clish#admin:x:0:0:admin:/var:/bin/sh#' /etc/passwd"
```

The router's filesystem is a writable overlay on top of a squashfs read-only base, and that edit survives a reboot. From that point on, `ssh admin@192.168.1.1` drops straight into a real root shell, no further injection needed. I didn't touch anything else on the device — this is a one-line change to one file, and it's just as easy to undo:

```
sed -i 's#admin:x:0:0:admin:/var:/bin/sh#admin:x:0:0:admin:/var:/usr/bin/clish#' /etc/passwd
```
## Why this probably isn't new
Adtran already has **CVE-2024-31977**, a ping/traceroute command injection in the 834-5 series, supposedly fixed in SmartOS 12.6.3.1. My 854-v6 is a different model, on a newer firmware (26.3.4.1), and still has a similar bug. Either the fix for that CVE never made it across the model line, or it regressed somewhere along the way.
## Disclosure timeline
- 2026-10-25 - bug found/confirmed
- 2026-11-30 - reported to `product.security@adtran.com`
- 2026-12-04 - Adtran acknowledged: same vulnerability already in coordinated disclosure, fixed in firmware 26.11.4.1 (released 2026-12-02); CVE being coordinated, publication date TBC
- 2026-12-08 - CVE published: CVE-2026-132192
## If you're on one of these
If you've got an Adtran router from your ISP and can get at its admin page, it's worth checking you're not affected and updating once a fix is out.
