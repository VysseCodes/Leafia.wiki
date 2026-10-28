<!--
title: Example: the Wireless mod
description: Design: today's Wireless CarPlay + Android Auto package laid out as a Leafia mod
published: true
date: 2026-10-27T00:00:00.000Z
tags: leafia, design, mods, example
editor: markdown
dateCreated: 2026-10-27T00:00:00.000Z
-->

# Example: the Wireless mod

> **Design.** Today this ships as the NEMESIS package `wireless.carplay.aa`. This page shows how it maps onto a Leafia mod and serves as the reference for mod authors.

## Folder

```
wireless-carplay-aa/
  mod.json
  settings.json
  CHANGELOG.md
  assets/icon.png
  hooks/classes.dex            DiPO / GPM / Iap2 / navigation / BtSettings changes as hooks
  patches/
    common/
      features.json            feature XML adds (wireless CarPlay/AA, hotspot, optional Wi-Fi)
      onebin.json              featurexml.cfg line edits per car
    ev6/                       per car set: stock md5s + library patches
      stock.json
      libautoreceiver_infobank.so.lpd    Android Auto turn-by-turn (whole-file delta)
    ev6_ca/  neev/  neev_ca/
    recipes/
      carplay-core-wifi.recipe           libCarPlayCore Wi-Fi sessions (byte hunks)
      carplay-audio-formats.recipe       libCarPlayAudio formats
      carplay-utils-converter.recipe     libCarPlayUtils converter
  files/
    lib/libleafiaaac.so           our own AAC encoder
```

## Parts → settings

| Today's part | Leafia | Setting |
|---|---|---|
| `1_projection` (feature flags, hotspot) | `projection`: feature XML + onebin edits | always on |
| `2_tbt` (turn-by-turn on cluster/HUD) | `tbt`: hooks + AA library delta | `tbt` toggle |
| `3_bridge` (CarPlay Bluetooth → iAP2 bridge) | `bridge`: hooks | `bridge` toggle (needs `tbt`) |
| `4_audio` (AAC music, Opus Siri/calls/mic) | `audio`: recipes + `libleafiaaac.so` | `audio` toggle |
| `5_menu` (Phone Projection → Device Connections) | **a hook in BtSettings (2.1.0)**, map in `maps/btsettings.json` | `menu` toggle (US/Canada) |
| `LEAFIA-WIFI-CLIENT` file | dropped in 2.0 | none: on a US EV6 the client and the hotspot couldn't stay connected together (one radio, no RSDB: every link shares the hotspot's channel, 5 GHz 36). For adb over Wi-Fi, join the car's hotspot instead (the `adb-wifi` mod) |

Until the hook runtime is proven on a car, the Java changes ship as today's per-car app builds (rebuilt on the unit from stock), owning those app files exclusively. Moving them to hooks is what lets other mods change the same apps.

## What it shows

- Car support declared in `mod.json`, with per-car patch sets.
- Optional parts driven by settings (`when`).
- A native library changed by small hunks (recipes) and one changed by a whole-file delta.
- A new file of our own (`libleafiaaac.so`).
- Log view: tags `DiPO`, `GPM`, `Iap2Server`, `EV6CPWL` and lines with `Leafia:`.
