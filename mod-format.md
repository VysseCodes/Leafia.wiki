<!--
title: Mod packages
description: Design: folder layout, mod.json and versioning
published: true
date: 2026-10-27T00:00:00.000Z
tags: leafia, design, mods
editor: markdown
dateCreated: 2026-10-27T00:00:00.000Z
-->

# Mod packages

> **Design.** Field names may still change before the first release.

A mod is one folder (zipped for download as `<id>-<version>.zip`). Each mod has its own folder; mods never share one.

```
<mod-id>/
  mod.json            identity, version, cars, what it provides
  settings.json       optional: the settings page (see Settings)
  CHANGELOG.md        what changed, in plain words
  hooks/              optional: classes.dex with hook classes
  patches/            optional: file changes, per car set
    common/           applies to every supported car
    <car-set>/        e.g. ev6, neev_ca
  files/              optional: new files to add
  assets/             icons and images for launcher / ★ / Settings entries
```

## mod.json

```json
{
  "id": "wireless-carplay-aa",
  "name": "Wireless CarPlay + Android Auto",
  "version": "1.1.0",
  "leafia": ">=2.0.0",
  "authors": ["VysseCodes"],
  "license": "AGPL-3.0",
  "description": "Wireless CarPlay and Android Auto with turn-by-turn on the cluster and HUD.",
  "cars": {
    "CVEV.USA.":   { "firmware": "260507", "set": "ev6" },
    "CVEV.CAN.":   { "firmware": "260206", "set": "ev6_ca" },
    "NEEV.USA.":   { "firmware": "260507", "set": "neev" },
    "NEEV23.USA.": { "firmware": "260507", "set": "neev" },
    "NEEV.CAN.":   { "firmware": "260206", "set": "neev_ca" }
  },
  "system": {
    "make": ["kia", "hyundai"],
    "region": ["USA", "CAN"],
    "platform": ["tcc803x"],
    "features": ["leafia.wifi"]
  },
  "requires": [],
  "conflicts": [],
  "parts": [
    { "id": "projection", "patches": "projection" },
    { "id": "tbt",    "patches": "tbt",    "when": "settings.tbt" },
    { "id": "bridge", "patches": "bridge", "when": "settings.bridge", "requires": ["tbt"] }
  ],
  "provides": {
    "settings_entry": { "title": "Wireless projection", "icon": "assets/icon.png" },
    "star_key": [],
    "launcher": []
  },
  "on": { "boot_completed": "hooks:com.example.Boot" },
  "logs": { "tags": ["DiPO", "GPM", "Iap2", "EV6CPWL"], "match": ["Leafia:"] }
}
```

| Field | Meaning |
|---|---|
| `id` | lowercase, `a-z 0-9 -`; never changes between versions |
| `version` | [semver](https://semver.org): bump the major number when settings or stored data change incompatibly |
| `leafia` | lowest Leafia version that can install it |
| `cars` | product prefix → firmware + which `patches/<set>` folder to use. Cars not listed are refused (see [overrides](/VysseCodes/Leafia/wiki/patching#overrides)) |
| `system` | which head units it's for: make, model, year, region, firmware, platform, features… each a list or `"all"`. See [System requirements](#system-requirements) |
| `requires` / `conflicts` | other mods, with optional version ranges: `"other-mod >=2.1 <3"` or `{"id": "other-mod", "version": "^2.1"}`. Ranges: `>=`, `>`, `<=`, `<`, `=`, `^` (same major), `~` (same minor), space-separated parts all must hold. A missing or too-old requirement isn't just an error: the Leafia app says which mod and version is needed and offers to install it (from a USB stick or adb). |
| `parts` | optional pieces; `when` ties a part to a setting, so turning a setting off rebuilds without it; a part's own `system` leaves it out on units it doesn't fit |
| `provides` | extension points: see [Hooks](/VysseCodes/Leafia/wiki/hooks) |
| `on` | events the mod wants (boot, projection connected, a shortcut broadcast…) |
| `logs` | which log lines belong to this mod: see [Logging](/VysseCodes/Leafia/wiki/logging) |

## Hooks: declared, ordered, never hidden

A mod with code names every [hook point](/VysseCodes/Leafia/wiki/hook-maps) it hooks, and how:

```json
"hooks": {
  "jar": "hooks.jar", "entry": "leafia.mods.wireless.Wireless",
  "points": {
    "framework.context_impl.start_service": "replace",
    "launcher.menu_list.load": "observe"
  }
}
```

| Mode | The hook may |
|---|---|
| `observe` | read arguments and the result |
| `change` | change arguments (before) or the result (after) |
| `replace` | skip the original method and give its result |

It hooks with `mod.hook(app.classLoader, "<point>", new MethodHook() {...})`. A point that isn't declared is refused, and a hook that does more than its mode is undone and logged.

- **Order on one method**: Leafia first, then mods (the ones a mod `requires` before it, otherwise by id). Every `observe`/`change` hook runs before a `replace` hook, so a replacement never hides another mod's hook.
- **Conflict**: two mods that both `replace` the same point. The later one isn't loaded; the app and `engine plan` say which two and which point. Turn one off. A mod that requires a mod that isn't loaded isn't loaded either.
- `engine plan` lists every point more than one mod hooks.

## System requirements

`system` says which head units a mod (or one of its `parts`) is for. Leave it out, or set `"system": "all"`, for any unit. Leafia checks it in two places: the patch engine refuses to apply the mod, and the hook runtime doesn't load it (the app shows it as **unsupported**, with the reason).

```json
"system": {
  "make":     ["kia", "hyundai"],
  "model":    ["CVEV", "NEEV", "NEEV23"],
  "name":     "all",
  "year":     ">=2022 <2025",
  "region":   ["USA", "CAN"],
  "firmware": [">=260206"],
  "product":  ["CVEV.USA.", "NEEV.CAN."],
  "platform": ["tcc803x"],
  "android":  "4.4.2",
  "onebin":   ["cvev_us", "neev_ca"],
  "features": ["leafia.wifi", "com.hkmc.software.connectivity.carplay", "!com.hkmc.hardware.ice"],
  "props":    { "ro.product.opt.stepofspec": ">=100" }
}
```

| Option | Where Leafia gets it | Example (US EV6) |
|---|---|---|
| `make` | model table in Leafia, or the owner's `car.make` | `kia` |
| `model` | first field of `ro.build.product` | `CVEV` |
| `name` | model table, or the owner's `car.name` | `EV6` |
| `year` | the owner's `car.year` (the unit doesn't know its model year; `ro.product.sop_year` is the production start) | `2023` |
| `region` | second field of `ro.build.product` | `USA` |
| `firmware` | last field of `ro.build.product` | `260507` |
| `product` | `ro.build.product`, by prefix | `CVEV.USA.0000.V015.012.260507` |
| `platform` | `ro.board.platform` | `tcc803x` |
| `android` | `ro.build.version.release` | `4.4.2` |
| `onebin` | `ro.mobis.onebindir` | `cvev_us` |
| `features` | `<feature name>` in `/system/etc/permissions`, plus `leafia.wifi` (a Wi-Fi chip answered on SDIO; the `wifi.module` feature file is there even on units without one) | 89 on the EV6 |
| `props` | any system property | |

Rules:

- Each option is a value or a list, and the unit must match one entry. `"all"` (or `"*"`) means any value, the same as leaving the option out.
- `"!x"` excludes: `"model": ["!DL3"]` is every model except DL3.
- `firmware`, `year`, `android` and `props` entries that start with an operator are version ranges (`>=`, `>`, `<=`, `<`, `=`, `^`, `~`, space-separated parts all hold), as in `requires`.
- `product` entries are prefixes, like the `cars` table.
- `features` is different: every entry must hold (has it, or with `!`, doesn't have it).
- Text matches ignore case. An unknown option name is an error, so a typo doesn't quietly allow every car.
- If a fact is unknown (no `car.year` set, a model not in Leafia's table), a requirement that lists values fails, and the reason says what to set in Leafia's settings.
- For several exact setups, give a list of objects: any one is enough.

```json
"system": [
  { "model": "CVEV", "region": "USA", "firmware": "260507" },
  { "model": "NEEV", "region": "CAN", "firmware": "260206" }
]
```

The owner can override it, at their own risk, in `leafia.json`: `"overrides": {"ignore_system": ["mod-id"]}` (or `true` for every mod). Leafia then loads or applies the mod and logs a warning. `leafiad engine plan` and the app both show what Leafia thinks the unit is (`leafia.engine.SystemCheck` prints it too).

## Signing: author keys and mod UUIDs

Every mod is signed by its author. A mod's **UUID comes from its author's key**, so nobody else can publish an update for it.

```
leafia-mod keygen my-author.key        # once: a key pair (keep the private key safe and backed up)
leafia-mod sign <mod folder> my-author.key
leafia-mod verify <mod folder>
```

- `sign` writes `META-LEAFIA/manifest.json` (id, version, UUID, public key, SHA-256 of every file) and `META-LEAFIA/signature` (ECDSA P-256 / SHA-256 over the manifest). ECDSA is built into Android 4.4, so the head unit checks it with no extra code.
- **First install**: Leafia shows the mod's UUID and asks you to confirm it.
- **Updates**: accepted only with the same UUID (same author key) and every file matching. A different key, an edited, added or missing file, or a mod reusing an installed mod's `id` with another UUID is refused.
- **Lost key**: updates can't be signed any more; a new key is a new mod (UUID). **Changing keys**: a statement signed by the old key names the new one (planned).
- **Leafia itself** is signed by the project's release key, built into Leafia.
- **Developer mode** loads unsigned local mods, with a warning.

## Rules for mod authors

- **Work side by side.** Use Leafia's hooks and extension points instead of replacing files. A whole-file replacement (`delta`, `app`) works, but no other mod can then touch that file. If Leafia lacks the hook you need, ask for it (or add it) in Leafia itself.

- Don't ship whole manufacturer apps or libraries. Ship hooks, hash-gated patches (stock md5 + changes) and your own files.
- Use hooks before patches, and extension points before hooks.
- Never write to `/system` from your own code. Ask Leafia through a part, or a hook running in the right app.
