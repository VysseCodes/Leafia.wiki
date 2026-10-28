<!--
title: Patch engine
description: Design: how Leafia changes files on /system, combines mods, and undoes it all
published: true
date: 2026-10-27T00:00:00.000Z
tags: leafia, design, patching, engine
editor: markdown
dateCreated: 2026-10-27T00:00:00.000Z
-->

# Patch engine

> **Design**, for review before it is built. Hooks are preferred; the engine is for what hooks can't do: native libraries, feature and config files, properties, and (until they become hooks) rebuilt apps.

## The goal: mods side by side

Mods must never overwrite each other. Leafia provides what a mod needs so it rarely has to replace a file: hooks into apps and the framework, extension points (launcher tiles, ★ keys, settings), properties and Android settings that Leafia sets and restores, and **binds** (a binary from the mod's own folder mounted over a stock one, nothing on disk changed). Where a mod does change a file, the engine combines it with every other mod's changes from the stock original, or refuses with the reason. It never lets one mod's version replace another's. A whole-file replacement (`delta`, `app`) owns that file; the plan notes it, and any second mod touching that file is refused. If a mod needs something Leafia can't do yet, the hook goes into Leafia (pull request), and then every mod can use it.

## Where it runs

`leafia-engine`, a Java program in the runtime jar, run as root by **leafiad** with `app_process` (like `am`/`pm`). It works with Android up or down. Byte work goes through **lpatch** (the hash-gated tool the 1.x package already uses). Only leafiad starts it, and only one runs at a time.

```
leafiad engine plan      what would change, conflicts, what needs a restart (writes nothing)
leafiad engine apply     build and install the current set of enabled mods
leafiad engine restore   put every file Leafia changed back to stock
leafiad engine status    every file Leafia owns: stock md5, mods applied, expected md5, live md5
```

## What a mod declares (`patches.json`)

```json
{
  "cars": { "CVEV.USA.": "ev6", "CVEV.CAN.": "ev6_ca", "NEEV.USA.": "neev" },
  "changes": [
    { "type": "add",    "path": "/system/etc/permissions/com.hkmc.software.connectivity.carplay_wireless.xml",
      "src": "files/carplay_wireless.xml", "mode": "644" },
    { "type": "props",  "path": "/system/build.prop", "set": { "persist.ium.support": "carplay" } },
    { "type": "lines",  "path": "/system/onebin/{onebin}/featurexml.cfg",
      "comment": ["/system/etc/permissions/com.hkmc.software.connectivity.carplay_wireless.xml"] },
    { "type": "recipe", "path": "/system/lib/libCarPlayCore.so", "recipe": "recipes/carplay-core-wifi.recipe" },
    { "type": "delta",  "path": "/system/lib/libautoreceiver_infobank.so", "delta": "{set}/libautoreceiver_infobank.tbt.lpd" },
    { "type": "app",    "path": "/system/app/HKMC_DiPO.apk", "delta": "{set}/HKMC_DiPO.bridge.lpd", "part": "bridge" },
    { "type": "setting","namespace": "global", "key": "screen_off_timeout", "value": "600000" },
    { "type": "prop",   "key": "persist.sys.iap2.wifi", "value": "t", "part": "bridge" }
  ]
}
```

- `{set}` is the car's patch-set folder (from `cars`, matched on the full product prefix); `{onebin}` is the car's onebin folder (`ro.mobis.targetdir`).
- `part` ties a change to a part in `mod.json`, which a setting can turn off (`when`). A change without `part` is always on.
- `{set}/stock` lists the stock md5 of every file the set expects.
- `"optional": true`: skip the change (and log why) when the stock file doesn't match, instead of refusing the whole mod (today's BtSettings menu fix).

## Change types and how they combine

Every file is always rebuilt **from its stock original**, with every enabled mod's changes applied in a fixed order (`requires` first, then mod id). Never patch-on-patch.

| Type | What | Two mods on one file |
|---|---|---|
| `add` | a new file (and mode) | conflict, unless both add identical bytes |
| `props` | `key=value` lines: set or remove keys | fine on different keys; same key with different values is a conflict |
| `lines` | text lines: comment out, uncomment, add, remove | fine unless they touch the same line differently |
| `recipe` | lpatch byte hunks, each with the stock bytes' md5 | fine if the byte ranges don't overlap (or write the same bytes) |
| `delta` | whole-file rebuild (`.lpd`, only from the exact stock file) | exclusive: any other change to that file is a conflict |
| `app` | delta → `classes.dex` → added to the stock APK → odex removed, dexopt, Dalvik cache filled | exclusive (until the app's changes are hooks) |
| `setting` | an Android setting (system/secure/global) | same key, different values: conflict |
| `prop` | a `persist.*` property, set live and saved in `/data/property`; `""` = unset; optional `mirror` (a live property init acts on, e.g. `sys.usb.config`) and `restart` (services) | same key, different values: conflict |
| `bind` | `src` (a file in the mod's folder) bind-mounted over `target` (`/sbin` or `/system/bin`), `service` restarted and checked by leafiad; stock back if it doesn't stay up; at every start | one per target |

## Stock baseline

For each file, in order:

1. Leafia's backup in `/data/leafia/stock/<path>` (taken once, the first time any mod touches the file).
2. The live file, if its md5 is in the set's `stock` list. It is backed up now.
3. A NEMESIS backup in `/data/nemesis/backup/*/` with a stock md5: used as the baseline. The engine reports which NEMESIS package changed the live file and asks to uninstall it (or to take the file over).
4. Otherwise the mod is refused for this car, with the md5 found and the md5s accepted. `leafia.json` `overrides.accept_baseline` (path + md5) accepts it at the owner's risk; that file is backed up as it is.

Settings are backed up the same way (their value before Leafia, once).

## State and checks

`/data/leafia/state/files.json` records, per file: stock md5, backup, the mods and versions that built it, and the expected result md5. Before every apply the engine checks that each owned file still has its expected md5. If something else changed it (NEMESIS, an OTA, a hand edit), the engine stops and reports that file instead of overwriting it.

## Apply, as a transaction

1. **Plan**: for every file affected by the change (mods turned on or off, versions, settings with `apply: rebuild`), build the new result in `/data/leafia/stage/` and check every md5. Nothing on `/system` changes in this step; a conflict or a failed check stops here, and the report lists each mod and the reason.
2. **Journal**: write `/data/leafia/state/journal` (every planned write, with the file it replaces).
3. **Hold**: with Android up, `pm disable` the apps whose files change (today's `apps_hold`), and re-enable them on every way out.
4. **Swap**: remount `/system` rw (leafiad's remount), copy each staged file next to its target and rename it into place, then remount ro.
5. **Apps**: remove the odex of rebuilt apps, dexopt, fill `/data/dalvik-cache`.
6. **Commit**: write the new state and delete the journal; release the held apps.

If the head unit loses power partway, leafiad finds the journal at the next start and either finishes the swap or rolls it back to the files recorded in the journal, before Android uses them.

## What needs a restart

The plan says which of these each change needs, and the app shows it before you confirm:

- **nothing**: settings changes read live by hooks; mods turned off (their hooks go inert).
- **app restart** (Leafia force-stops the app): a rebuilt app, or a library only that app loads.
- **head-unit restart**: feature files and properties (read at boot), libraries used by the framework or system_server, a new mod with code.

## The Wireless mod on the engine

| Today (1.x part) | Engine changes |
|---|---|
| 1 projection: feature XMLs, `build.prop`, `featurexml.cfg`, hotspot XML where missing | `add` (XMLs), `props` (`persist.ium.support=carplay`), `lines` (comment the two wireless lines in the car's `featurexml.cfg`), `add` + `optional` (hotspot) |
| Wi-Fi client (opt-in file) | dropped: client and hotspot can't stay connected together on one radio |
| 2 turn-by-turn: GPM, DiPO, Iap2, navigation, AA library | `app` deltas per car, `delta` for `libautoreceiver_infobank.so` (per car: US stock in `common/`, Canada Ioniq 5 its own) |
| 3 CarPlay bridge: DiPO, Iap2 | `app` deltas (the bridge build replaces the turn-by-turn build of the same app: part `bridge` picks which delta) |
| 4 audio: libCarPlayAudio/Utils, libleafiaaac | `recipe` ×2, `add` (`libleafiaaac.so`) |
| 5 menu: BtSettings | `app` delta, `optional` (only where the stock file matches) |
| Core Wi-Fi sessions: libCarPlayCore | `recipe` |

Later, the app changes move to hooks one by one; each one that does stops being exclusive, so other mods can change the same app.
