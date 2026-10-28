<!--
title: Hook maps
description: Leafia's named hook points and the per-car maps that make them work
published: true
date: 2026-10-28T00:00:00.000Z
tags: leafia, hooks, maps
editor: markdown
dateCreated: 2026-10-28T00:00:00.000Z
-->

# Hook maps

Mods (and Leafia itself) never use an app's own class or method names. The Hyundai/Kia apps are obfuscated, and the names change with every build. Leafia gives each thing it can hook a **stable name**, a hook point, and keeps a **map per car** that says what that name is on that car. Like a game server API: plugins call `BeginPlay`, the framework knows where it is.

```java
Points.hook(app.classLoader, "launcher.menu_list.load", new MethodHook() { ... });
Points.call(cl, "btsettings.projection_helper.open_other_page", null, context);
```

## The catalogue (`core/hookpoints/<app>.json`)

Each point has its stable id, its kind (class, method, constructor, field), the app it's in, and a description of how to **find it by its shape**: the constructor's parameter types, the fields and methods a class has, the strings in its code, or a code pattern for things only recognisable by how they're called. The framework (Android's own classes) is catalogued too, so a car with a different framework is caught.

A mod that needs something no point covers asks for a new point in Leafia (pull request). Then every mod can use it.

## The maps (`maps/<make>/<model>/<region>/<firmware>/`)

- `car.json`: the product prefixes it covers, the **md5 of each stock file** the names came from, which files belong to which app, and the status.
- one `<app>.json` per catalogue file: point id → that build's class, method (with parameter and return types), constructor or field.

`tools/map-car.py <stock tree> --make … --model … --region … --firmware … --products …` builds a car's map from its full stock `/system`. Every point must match **exactly once**, or nothing is written. Names only: no app code.

**Every map must have every point.** `tools/check-maps.py` (in the tests) fails otherwise. So adding a hook point means mapping it for every car, and adding a car means mapping every point.

## Status, and when Leafia runs

| Status | | Leafia on that car |
|---|---|---|
| none | no map for this make/model/region/firmware, or one that misses a point | hooks and mods off; the Leafia app says why |
| mismatch | a stock app isn't the build the map was made from | off |
| mapped | every point found from the stock files, not checked on a car | off, unless `leafia.json` `"testing_maps": true`, or this unit passed `engine verify-map` |
| verified | mapped, and checked on a real car (record in `car.json`) | on |

`leafiad engine verify-map` (on the car) loads each mapped app's own code with its own class loader, without starting it, and resolves every entry with its exact types. It writes `/data/leafia/state/map-check.json`. That report is what marks a map verified in the repo.

A file a mod replaced (an app delta) is checked against Leafia's stock backup, so the map still fits.

## Cars

| Map | Status | From |
|---|---|---|
| `kia/ev6/usa/260507` | mapped (66 points) | the full EV6 image |
| Kia EV6 Canada, Hyundai Ioniq 5 US/Canada | none | need full stock kits (only their projection apps are collected so far) |
