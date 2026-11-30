---
title: "Tools for VEX TM, Part 2: A Year of Changes"
date: 2026-11-21T12:00:00Z
draft: false
tags:
- Guides
---
It's been almost a year since I [wrote about the tool I built](/guides/tools-for-vex-tm/) to automate lighting, music and camera switching for our VEX competition. That version worked, in that it got us through the event, but it was also exactly what it looked like: a Flask app, a folder of JSON files, and a lot of hope. The moment we started talking about running it every year, for more fields, with more people touching it, all of that hope turned into a todo list.

So this year it got a full rewrite, and then kept growing well past the point of "rewrite." What started as "let's make the automation more robust" ended up as a FastAPI + Postgres + Redis backend, a proper React admin app, a dozen new integrations, a public-facing team site, and enough features that I've genuinely lost track of which ones shipped in which week. This post is the tour of what's new since last December.

## Why rewrite it at all

The original tool had one job and one copy of itself. If it crashed mid-match, you lost field state. If two people opened the config editor at once, you lost whichever save happened second. If you wanted a second instance for redundancy, you had two folders of JSON files quietly disagreeing with each other. None of that mattered much for a single field in a school hall, but the plan this year was more fields, more people on the desk, and a genuine appetite for "what if this is just how we run the event every year."

So the rule I set for the rewrite was: **Postgres is the source of truth, Redis is disposable.** Match state, team data, integration config, automations, and audit logs all live in Postgres behind SQLAlchemy models and Alembic migrations. Redis handles the things that are fine to lose on a restart: sessions, the leader-election lock, pub/sub for the event bus, timer runtime state, caching. If Redis falls over, the app is supposed to degrade, not die; `/healthz` and `/readyz` report it, but matches keep running.

## High availability, and an actual leader election

Running more than one copy of the backend raises an obvious question: who talks to the ATEM? Who holds the WebSocket to Tournament Manager? You really don't want two processes issuing the same OSC command or fighting over which camera is live.

The answer was a proper leader election over a Redis lock:

```python
# simplified from backend/modules/leader/
LOCK_KEY = "qecomp:leader:lock"
LOCK_TTL = 30  # seconds

async def try_acquire(redis, pod_identity: str) -> bool:
    return await redis.set(LOCK_KEY, pod_identity, nx=True, ex=LOCK_TTL)

async def renew(redis, pod_identity: str) -> bool:
    # Lua script: only renew if we still hold it
    return await redis.eval(RENEW_SCRIPT, 1, LOCK_KEY, pod_identity, LOCK_TTL)
```

Only the elected leader runs the integration clients, the automation engine, timers, the scraper and the predictor. Every other node just serves the API and the SPA, and quietly proxies any integration or timer call to whichever node currently holds the lock. When a node is promoted it starts those services; when it's demoted, it tears them down *before* releasing the lock, which is the bit that actually stops two nodes briefly thinking they're both in charge. Sitting in front of all this is a pair of HAProxy instances that route to whichever node is leader, so from the outside the cluster just looks like one app that happens not to fall over when a pod restarts.

## New integrations: lights, PTZ, and a side project

OSC and the ATEM are still there, but the integration list grew a lot:

- **WLED**, for the cheap ESP32-based LED controllers we used for field-perimeter lighting.
- **OSC, generalised**: rather than being hardcoded to the ZerOS console, it's now a proper controller abstraction any OSC-speaking device can plug into, including driving virtual sliders on the lighting desk from Art-Net.
- **PTZ cameras over VISCA/IP**, so the camera automation isn't limited to switching ATEM inputs; it can also pan/tilt/zoom a camera to track a field automatically. (Fun fact: `uvloop` doesn't implement `sock_sendto`, so the VISCA sender has to fall back to a plain blocking `sendto` in a thread. Found that one the hard way.)
- **OBS**, as an alternative to a hardware switcher, with the same automation triggers.

The lighting side also spun off into its own small project: an Art-Net proxy that lets a few people independently "point" moving-head fixtures at positions on a map of the field, which was more fun to build than it had any right to be, but that's really a post of its own.

## Automations are config, not code

The old `actions.json` mapping is gone, replaced by a proper automation engine that reads YAML with Jinja2 templating, so conditions and values can reference the live event payload instead of being hardcoded:

```yaml
- name: "Field goes active"
  on: fieldActivated
  when: "{{ event.field_id in [1, 2, 3] }}"
  actions:
    - type: lighting
      preset: "{{ 'bright_white' }}"
    - type: video
      camera: "{{ event.field_id }}"
    - type: audio
      command: play
```

Automations are editable entirely from the admin UI, with no SSH and no hand-edited YAML on the server. That's actually a hard rule in the project now: operators manage everything through the UI, full stop, with one break-glass local-admin login as the only exception. It also means automations can be exported and version-controlled as plain YAML, so a config that works well for one event can be diffed and reused for the next.

## Comms, notifications, and the teleprompter

A whole module appeared that didn't exist last year: **comms**. Emcee stations get a synced timer, cues, a match preview, and the ability to switch what Tournament Manager's audience display is showing, all driven server-side so every screen agrees on the time left. It merged with what was originally a separate teleprompter feature, since in practice they're the same desk doing the same job.

Alongside that:

- **Notifications**, including real Web Push, so a team can get a phone alert that their match is coming up without anyone needing to install an app.
- **Rooms**, public pages where a team punches in their room number and gets a live stream embed and a pop-up before their match. This existed in a basic form last year, but it's now backed by the same event bus as everything else instead of a polling thread.
- **Button pages**, a Stream-Deck-style grid of action buttons with a visual builder, drag-and-drop ordering, icons and confirmation prompts, handy for the things you don't want fully automated but still want to be one tap away.
- **Per-team checklist and pit admin**, so inspection status, the 360° bot video and the team video can be tracked and chased without a clipboard, plus lost-and-found alerts that go straight to a team's room page.

## Overlays, recordings, and a capture agent

OBS overlays got a proper rework: VRC, IQ, and single-team layouts, with an operator UI for spotlighting a team and an opt-in for showing a robot's name on stream. The team-video and 360° clips got replaced by **chroma-keyed bot and team photos**, composited live rather than played back as a separate video, which turned out to look a lot cleaner on stream.

Recording matches automatically used to mean someone remembering to hit record. Now there's a **capture agent**, a small service that can start a recording from a field ID (using whatever match was last assigned to that field), upload the finished file to S3-compatible storage, and delete the local copy once the upload is confirmed. For anyone running this off a Mac rather than a dedicated box, it's packaged as **TMTools Capture.app**, a menu-bar tray app (py2app + rumps) that stores its API key in the Keychain and needs nothing more exotic than Homebrew ffmpeg. There's also a lightweight clip recorder built into the browser for anyone who just wants to grab a short highlight without touching the capture agent at all.

Those recordings then show up automatically on each team's profile and on the public site, alongside direct links from the match schedule.

## Team profiles, and a predictor that keeps its opinions private

Team pages now pull from both Tournament Manager and the public VEX Events API, scraping season stats to build a profile per team. There's also a predictor, an OPR-based regression, that flags teams as `high_potential`. Deliberately, the actual predicted score is never exposed anywhere, API included; only the boolean. It's meant to help spot a team worth watching, not to hand out a number that gets treated as gospel (or that someone screenshots and starts an argument about).

## A public site people might actually bookmark

The team-facing site got rebuilt from a single static page into something with real navigation: rotating leaderboards, a finals ranking against previous competitions, match recordings linked from match numbers, team logos and links, and a mobile layout that doesn't require pinch-zooming. It's also properly on-brand now, with a configurable palette, typography and dark mode, rather than whatever Bootstrap defaults happened to be lying around.

## The admin app got the same treatment

The admin interface moved off server-rendered Flask pages entirely and into a React + Vite SPA, including the public-facing pages (the team site, rooms, overlays, the teleprompter) as routes in the same app rather than separate hand-written HTML. That sounds like a simplification and mostly is: the backend now just serves the API and a built SPA bundle, so there's one set of pages and one deploy, instead of a pile of Jinja templates drifting out of sync with everything else. The UI itself went through a redesign too, with a flatter, neutral look, a navbar grouped into labelled menus instead of a wall of links, and genuinely usable on a phone or iPad rather than "technically renders."

## Going properly open source

The project also picked up a proper licence, PolyForm Noncommercial with additional terms, and a README that actually matches what's in the repo, with Compose examples that are tested rather than aspirational. If you want to poke around without standing up Postgres, Redis and three integrations, there's now a **[new demo](https://tmtools-demo.vmd1.dev/)**, built by GitHub Pages and running the exact same SPA against a fake in-browser API: an in-memory database, a per-field match simulator, and fake versions of every integration, all client-side. Nothing you do there is saved, and reloading resets it, but it's a genuinely good way to see how the automation, comms and overlays fit together without touching a real event.

## Final thoughts

Last year's post ended with "it's like having a full production crew, but it's just code." A year on, that's still true, except now the crew has a proper roster: a backend that survives a pod restarting mid-match, lighting and camera integrations that don't care which device sent them, a predictor that knows when to shut up, and a public site people actually want to look at. None of it happened in one sitting. It's close to a year of small fixes and bigger rewrites, most of them triggered by something that went slightly wrong the last time we ran it live.

The project also moved repos this year, from `vmd1/vex-tm-tools` to [github.com/aroboticsteam/tmtools](https://github.com/aroboticsteam/tmtools), and the **[new demo](https://tmtools-demo.vmd1.dev/)** is the fastest way to see it without installing anything.
