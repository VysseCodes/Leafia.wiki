<!--
title: Updates
description: Design: updating Leafia and mods without NEMESIS
published: true
date: 2026-10-27T00:00:00.000Z
tags: leafia, design, updates
editor: markdown
dateCreated: 2026-10-27T00:00:00.000Z
-->

# Updates

Leafia updates itself and every mod from **a USB stick (in the Leafia app) or adb**. Nothing is downloaded from the internet, and the head unit's own over-the-air updates are blocked by default. NEMESIS isn't needed.

## From a USB stick

1. Put the zips in **`LEAFIA/updates/`** on a USB stick: mod packages (`tools/mkmodpkg.sh`) and Leafia releases (`tools/mkrelease.sh`).
2. In the Leafia app: **Check USB for updates**. For each zip it shows what installing would do:

| Shown | Meaning | Button |
|---|---|---|
| New mod | not installed; the author key's UUID is shown to confirm first | Install |
| Update from x.y | same author key as the installed mod, newer version | Update |
| Already installed | same version | Reinstall |
| Older than the installed | needs `--force` over adb | none |
| Can't install: … | bad or missing signature, a different author's key, wrong car (system requirements), needs a newer Leafia, not a Leafia zip | none |
| Leafia x.y | a Leafia release, signed with Leafia's release key | Update Leafia |

3. After installing mods, back on the main screen, Leafia shows the plan and applies it. A Leafia update runs its own installer, then offers a restart. Mods and settings stay.

The stick can't be read while **ADB over USB** is on: the port is then in computer mode. The app says so when it finds no stick. Leafia's Wireless mod keeps a stick from starting wired Android Auto.

## Over adb

```
adb push leafia-2.1.0.zip /data/local/tmp/
adb shell "/system/bin/leafiad engine update-leafia /data/local/tmp/leafia-2.1.0.zip"
adb shell "/system/bin/leafiad engine install /data/local/tmp/mod.zip --uuid <author uuid>"
```

## Keys

- **Mods**: each author's own key; the mod's UUID comes from it ([signing](/VysseCodes/Leafia/wiki/mod-format#signing-author-keys-and-mod-uuids)). An update must carry the installed mod's UUID.
- **Leafia**: one release key (UUID `7c8adfcb-bf60-88ac-9389-62e9d43728e1`), built into the engine. A release signed with anything else is refused, and its installer never runs. The private key is kept offline by the maintainer; losing it means a new key and a release that announces it (installed over adb).
