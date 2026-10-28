<!--
title: Patching and combining mods
description: Design: stock baseline, backup once, rebuild from stock, conflicts and overrides
published: true
date: 2026-10-27T00:00:00.000Z
tags: leafia, design, patching
editor: markdown
dateCreated: 2026-10-27T00:00:00.000Z
-->

# Patching and combining mods

> **Design.**

## Finding the stock baseline

For every file a mod changes, Leafia needs the **stock original**: the exact bytes the firmware shipped (md5 listed in the mod's patch set). In order:

1. **Leafia's own backup** in `/data/leafia/stock/<path>`, if it was taken before.
2. **The live file**, if its md5 is the stock md5. It's backed up now, once.
3. **A NEMESIS backup**: if the live file was changed by a NEMESIS package, Leafia looks in `/data/nemesis/backup/<package>/` for a copy whose md5 is stock and uses that. Leafia logs which package changed the live file. Uninstalling that NEMESIS package later would put its backup back over Leafia's result, so Leafia offers to take the file over: it marks the file as Leafia's and recommends uninstalling the package.
4. **Nothing matches**: Leafia doesn't patch anything for that mod, and logs the file, the md5 it found and the md5s it accepts.

## Overrides

You can install anyway, at your own risk, with an entry in `/data/leafia/leafia.json` (or `LEAFIA/leafia.json` on a USB drive, read once and copied in):

```json
{
  "overrides": {
    "accept_baseline": [
      { "path": "/system/app/HKMC_DiPO.odex", "md5": "<the md5 you have>",
        "reason": "my own build" }
    ],
    "allow_car": [ { "mod": "wireless-carplay-aa", "prefix": "CVEV.CAN.", "firmware": "250818" } ],
    "allow_conflict": [ { "mods": ["mod-a", "mod-b"], "file": "/system/lib/libX.so" } ]
  }
}
```

- `accept_baseline` is per file **and** per md5, so it can't silently cover a file that changes later. The file is still backed up first, so uninstall returns to your file, not to stock.
- Every override in use is shown in the app and written at the top of every install log.
- A patch that doesn't fit still fails: an override only skips the check, it doesn't make bytes appear.

## Combining patches on one file

Leafia always rebuilds `file = stock + every enabled mod`, in dependency order (`requires` first, then by id). How finely mods can share a file depends on the file type:

| File | Unit a mod changes | Two mods combine when… |
|---|---|---|
| Native `.so` | byte ranges, each with the expected stock bytes | ranges don't overlap |
| Native `.so`, whole-file delta (`.lpd`) | the whole file | only one mod uses a whole-file delta on it |
| App code (Java) | **hooks** (preferred), or replaced methods | hooks always chain; replaced methods must differ |
| XML / feature files / `onebin` cfg / props | one key, element or line | they touch different keys |
| New files | the whole file | always (two mods adding the same path conflict) |

## When mods can't be combined

Nothing is written. Leafia shows and logs, for each problem:

```
CONFLICT /system/lib/libautoreceiver_infobank.so
  wireless-carplay-aa 1.1.0   bytes 0x1c4000-0x1c4200 (part tbt)
  aa-tweaks 0.3.0             bytes 0x1c4100-0x1c4140
  reason: byte ranges overlap
  options: turn off one of them, or set allow_conflict (later mod wins)
```

Other reasons it reports: stock md5 not found (with the md5 seen), car or firmware not supported, missing or too-old `requires`, a listed `conflicts` entry, a hunk whose expected bytes aren't there, and a file changed outside Leafia since the last build.

## Tools

The current tooling already works this way: `lpatch check/apply` (hash-gated recipes), `lpatch delta` (rebuild a file from `.lpd` only from the exact stock original). Leafia's engine grows out of `lpatch`.
