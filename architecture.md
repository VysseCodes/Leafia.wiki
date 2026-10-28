<!--
title: How Leafia works
description: Design: the parts of Leafia and how a mod gets onto the head unit
published: true
date: 2026-10-27T00:00:00.000Z
tags: leafia, design
editor: markdown
dateCreated: 2026-10-27T00:00:00.000Z
-->

# How Leafia works

> **Design.** Not built yet; details may change.

Leafia is a mod manager for Gen5W head units. Mods don't write to `/system` themselves. They describe what they want and Leafia does the work: it backs up stock files, combines every enabled mod's changes, installs the result, gives each mod a settings page, and updates Leafia and the mods.

## Parts

| Part | What it is |
|---|---|
| **Leafia app** (`leafia.app`) | Mod list, settings pages drawn from each mod's `settings.json`, logs, updates. Always has its own app-menu tile and an "Open Leafia" ★-key choice (built in, not a mod). First version works on a car: it shows the hook runtime status and the installed mods. |
| **leafiad** | Native root daemon (static ARM, no libc). Backup, merge, file swap, remount, dexopt. Talks to the app over a Unix socket and checks the caller's uid. Also runs with Android down (from a NEMESIS package or a rescue USB stick). |
| **Hook runtime** | One change to `app_process` that lets mods hook Java methods in any app at runtime. Leafia chains every mod's hooks. See [Hooks](/VysseCodes/Leafia/wiki/hooks). |
| **Boot hook** | Starts leafiad at boot and runs the boot-loop guard. See [Installing Leafia](/VysseCodes/Leafia/wiki/install). |

## What happens when you enable a mod

1. **Check**: the mod supports this car (product prefix and firmware) and its `requires` are met.
2. **Baseline**: for each file the mod changes, find the stock original ([Patching](/VysseCodes/Leafia/wiki/patching)). No baseline → stop and log why.
3. **Back up once**: the first time any mod touches a file, its stock copy goes to `/data/leafia/stock/`. It's never taken again.
4. **Build**: rebuild the file from stock with *every* enabled mod applied in order. A file is never patched on top of a patched file.
5. **Conflicts**: if two mods can't both apply, nothing is written; Leafia lists each mod and the reason.
6. **Swap**: stop the affected apps, remount, write, dexopt and fill the Dalvik cache, restart the apps.
7. **Record**: which mods built each file and the md5 the result must have. If someone else changes the file later, Leafia notices and asks before touching it.

Disabling a mod rebuilds the same files without it. Disabling every mod writes back the stock bytes.

## Where things live

```
/data/leafia/
  leafia.json          Leafia's own config (overrides, update sources)
  mods/<mod-id>/       installed mod packages (one folder each)
  settings/<mod-id>.json   your choices for each mod
  stock/<path>         stock originals, backed up once
  state.json           which mods built which file, expected md5s
  logs/                main log + per-mod views
  boot/                boot-loop guard counter
```

## Design rules

- Your unit, your choice: Leafia warns, logs and asks, but overrides exist (see [Patching](/VysseCodes/Leafia/wiki/patching)).
- Every failure is logged with the mod, the file and the reason.
- Uninstall always gets back to the files you had before Leafia.
- Mod authors describe; Leafia implements. Launcher entries, ★-key actions and Settings entries are settings in `mod.json`, not patches.
