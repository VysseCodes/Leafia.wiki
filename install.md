<!--
title: Installing Leafia
description: Design: installing with NEMESIS, standalone, or with root; boot guard
published: true
date: 2026-10-27T00:00:00.000Z
tags: leafia, design, install
editor: markdown
dateCreated: 2026-10-27T00:00:00.000Z
-->

# Installing Leafia

> **Design.**

## Three ways in

| You have | Install | Root comes from |
|---|---|---|
| NEMESIS | Leafia as a NEMESIS package (`Leafia.zip`) | NEMESIS's root daemon (`nemesis root -c`) |
| Nothing | Leafia's own USB installer through Engineering Mode > USB Copy > DSP > Update OTA, the same entry NEMESIS uses | leafiad, started by Leafia's boot hook |
| Another root | push `Leafia.apk` + `leafiad`, run `leafiad install` as root | leafiad |

Leafia never needs SUID binaries (`/system` is mounted `nosuid`). leafiad runs as root from the boot hook and serves the app over a Unix socket, checking the caller's uid.

## Boot hook

- Cold boot: init runs `/system/etc/install-recovery.sh` (`flash_recovery`). QuickBoot: `/system/etc/qb_runtime.sh`.
- Leafia adds a marked `LEAFIA_HOOK` block to each. If NEMESIS is installed, its lines stay and Leafia's block goes after them. Uninstall removes only Leafia's block.
- Remounting `/system` keeps the existing `nosuid`/`nodev` flags (dropping them makes the kernel refuse the remount).

## Boot-loop guard

1. The boot hook adds one to `/data/leafia/boot/count` at every boot.
2. leafiad sets it back to 0 a while after Android finishes booting.
3. Count reaches 2: the hook runtime is turned off for the next boot and the app says why.
4. Count reaches 3: every file Leafia changed is restored from `/data/leafia/stock/`.

**Rescue stick**: a Leafia rescue `ota_package.tar` on a USB drive (DSP > Update OTA) restores every stock backup and turns Leafia off, even when Android doesn't come up.

## Uninstall

Turns every mod off (the files go back to stock), removes the hook runtime and the boot hook blocks, then Leafia itself. `/data/leafia/stock/` is deleted only after every file is confirmed stock again.
