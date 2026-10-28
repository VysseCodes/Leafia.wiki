<!--
title: Logging
description: Design: one main log, per-mod views, exports
published: true
date: 2026-10-27T00:00:00.000Z
tags: leafia, design, logging
editor: markdown
dateCreated: 2026-10-27T00:00:00.000Z
-->

# Logging

> **Design.**

Leafia logs as much as it can in one place, and each mod sees a filtered view of it.

## What goes in

- Leafia's own steps: baseline checks, backups, every patch applied, conflicts, swaps, dexopt, restarts, updates. Each line has the mod id and file.
- Every mod's own lines: `Leafia.log(id, level, msg)` from hooks, or logcat tag `Leafia/<mod-id>` from anything else.
- logcat (main, system, events, radio) and the kernel log, captured by leafiad into a ring of files.
- Crashes and ANRs (tombstones, `traces.txt`) as they appear.

Stored in `/data/leafia/logs/` with a size cap (oldest dropped first). Nothing per-car (VIN, serials, phone numbers, accounts) is added by Leafia. Lines from stock apps are kept as they are, so check a log before posting it publicly.

## Per-mod views

`mod.json` says which lines belong to the mod:

```json
"logs": {
  "tags": ["DiPO", "GPM", "Iap2Server"],
  "match": ["Leafia:", "EV6CPWL"],
  "packages": ["com.daudio.app.dipo"],
  "crashes": true
}
```

- `tags`: logcat tags. `match`: text anywhere in the line. `packages`: every line from those apps' processes. `crashes`: their tombstones/ANRs.
- The mod's page in the app shows that view live, and a **Share log** button saves it to USB or sends it over ADB.
- Leafia's install lines for the mod are always in its view.

## Failures

Every failure is logged with: what was being done, the mod and part, the file, what was expected and what was found, and what Leafia did about it (nothing written, rolled back, skipped). The app shows the newest failures on its main page until you dismiss them.
