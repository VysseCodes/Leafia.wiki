<!--
title: Settings
description: Design: settings.json, how Leafia draws a mod's settings page
published: true
date: 2026-10-27T00:00:00.000Z
tags: leafia, design, settings
editor: markdown
dateCreated: 2026-10-27T00:00:00.000Z
-->

# Settings

> **Design.**

A mod describes its settings in `settings.json`. Leafia draws the page, saves your choices in `/data/leafia/settings/<mod-id>.json`, and either rebuilds the mod's files or tells the running mod.

```json
{
  "version": 1,
  "groups": [
    { "id": "main", "title": "Wireless projection" },
    { "id": "advanced", "title": "Advanced" }
  ],
  "settings": [
    { "key": "tbt", "group": "main", "type": "toggle", "default": true,
      "title": "Turn-by-turn on cluster and HUD", "apply": "rebuild" },
    { "key": "bridge", "group": "main", "type": "toggle", "default": true,
      "title": "CarPlay Bluetooth bridge", "apply": "rebuild",
      "requires": { "tbt": true } },
    { "key": "log_level", "group": "advanced", "type": "choice", "default": "info",
      "options": [ { "value": "info", "title": "Normal" }, { "value": "debug", "title": "Debug" } ],
      "apply": "live" }
  ]
}
```

## Types

| `type` | Extra fields |
|---|---|
| `toggle` | `default: true/false` |
| `choice` | `options: [{value, title}]` |
| `number` | `min`, `max`, `step`, `unit` |
| `text` | `max_length`, `pattern` |
| `action` | a button: `run` names a hook or broadcast |
| `info` | read-only text or a value the mod reports |

Every setting can have `title`, `summary`, `warning` (shown before turning it on), `requires` (other settings that must be set), and `group`.

## `apply`

- `rebuild`: changes which parts or patches are installed. Leafia rebuilds the affected files and restarts the apps or the head unit (it says which before you confirm).
- `live`: read at runtime. Hooks read it through `Leafia.settings("<mod-id>")`. Other code reads it from the provider `content://leafia.settings/<mod-id>`. Leafia broadcasts `leafia.intent.action.SETTINGS_CHANGED` with the mod id.

## Upgrades

`version` is the settings file's own version. When a new mod version renames or removes keys, it ships `migrate` rules (`{"from": "old_key", "to": "new_key"}`). Unknown keys are kept, not deleted, so going back a version doesn't lose your choices.
