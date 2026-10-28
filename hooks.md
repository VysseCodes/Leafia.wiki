<!--
title: Hooks and extension points
description: Design: change behaviour without patching files
published: true
date: 2026-10-27T00:00:00.000Z
tags: leafia, design, hooks
editor: markdown
dateCreated: 2026-10-27T00:00:00.000Z
-->

# Hooks and extension points

> **Design.** The hook runtime still needs a feasibility test on a real unit.

Patched files are hard to combine; hooks are not. Leafia offers three levels. Use the highest one that works:

1. **Extension points**: declare it in `mod.json`. No code.
2. **Hooks**: Java code that runs before, after or instead of a stock method, in any app.
3. **Patches**: hash-gated file changes, for native code and data files ([Patching](/VysseCodes/Leafia/wiki/patching)).

## Extension points

| `provides` key | What you get | Fields |
|---|---|---|
| `launcher` | an entry in the home screen's app menu | `id`, `title`, `icon`, `intent` |
| `star_key` | a choice in the stock ★ settings lists (head unit and steering wheel) | `id`, `title`, and `activity` (`package`, `class`) or `broadcast` |
| `settings_entry` | an entry in Settings (your settings page, or your own activity) | `title`, `icon`, optional `intent` |
| `toast` | permission to show driver toasts through `Leafia.toast()` | — |

```json
"provides": {
  "launcher": [ { "id": "dash", "title": "Dashcam", "icon": "assets/dash.png",
                  "intent": { "component": "org.example.dash/.Main" } } ],
  "star_key": [ { "id": "dash-snap", "title": "Save dashcam clip",
                  "broadcast": "org.example.dash.SNAP" } ]
}
```

Leafia implements each extension point once, for everyone. Two mods adding launcher entries never touch the same file.

How they're done on the unit (subject to car tests):

- **★ keys (work on a car):** a mod's `star_key` actions show up as extra choices in the stock ★ settings lists, for both the Nav (head-unit) ★ and the steering-wheel ★. Nothing changes until the owner picks one there; then pressing that key runs the mod's action. If the mod is removed, its choices disappear and a key that was set to one goes back to "None".
- **Launcher (works on a car):** the stock launcher only keeps apps from its own built-in list, so Leafia's hook adds each registered app to that list, with the app's own icon and label. A new entry is saved into the first empty slot of the all-apps menu, and from then on it's an ordinary menu item: the owner can move it with Edit menu. Turning a mod off hides it in both apps; uninstalling it removes it from the saved menu.
- **Settings:** needs a hook.

**Events** (`"on"` in `mod.json`): `boot_completed`, `projection_connected` / `projection_disconnected` (CarPlay or Android Auto, wired or wireless), `navigation_state`, the stock `*_SHORTCUT` key broadcasts, and `settings_changed`.

## Hooks

The hook runtime is loaded into every app process (and `system_server`) by one change to `app_process`, the way Xposed does it on Dalvik. It works on a US EV6: hooks run in the zygote and in every app, and the launcher entry above is built from them.

A mod with code names its jar and entry class in `mod.json`:

```json
"hooks": { "jar": "hooks.jar", "entry": "example.hello.Hello" }
```

The entry class extends `leafia.hook.ModEntry`. Leafia loads it in the zygote and calls it once there, then in every app as it starts:

```java
public final class Hello extends ModEntry {
    @Override public void zygoteInit(ModContext mod) {
        mod.log("greeting: " + mod.settingString("greeting", "hi"));
    }
    @Override public void appLoaded(ModContext mod, LoadedApp app) {
        if (!"com.android.launcher3".equals(app.packageName)) return;
        Hooks.findAndHookMethod("com.android.launcher3.view.a.g", app.classLoader, "load", new MethodHook() {
            @Override protected void afterHookedMethod(Param p) { mod.log("menu loaded: " + p.getResult()); }
        });
    }
}
```

`ModContext` gives the mod its id, version, settings (`setting`, `settingString`, `settingBoolean`, `settingInt`: the owner's value, else the `settings.json` default) and a log tagged with its id. The hook API below has the same shape as Xposed's (`findAndHookMethod`, `beforeHookedMethod`/`afterHookedMethod`, `setResult`). The draft design below used annotations instead; the shipped API is this one.

```java
@LeafiaHook(app = "com.daudio.app.dipo", cls = "com.daudio.app.dipo.service.q",
            method = "a", sig = "(Ljava/lang/Object;)V")
public class ReconnectFix implements Hook {
    public void before(Call c) { /* inspect or change args, or c.returnEarly(x) */ }
    public void after(Call c)  { /* inspect or change c.result() */ }
}
```

- Several mods can hook the same method. Leafia runs them in order (`priority`, then dependency order). If two mods both **replace** a method's result, Leafia reports it like a conflict and the later one wins.
- Hooks are matched by class, method and signature, and checked against the app's md5 so they don't land in a different build silently.
- Turning a mod off unloads its hooks at the next app start; no file rebuild needed.
- `Leafia.settings(id)`, `Leafia.log(id, …)` and `Leafia.toast(…)` are available inside hooks.

Not covered by hooks: native libraries (`.so`), feature/config files, and anything that runs before `app_process` (init services, kernel). Those stay [patches](/VysseCodes/Leafia/wiki/patching).

## Safety

If the head unit fails to finish booting twice in a row, the boot guard turns the hook runtime off. A third failure restores stock files. See [Installing Leafia](/VysseCodes/Leafia/wiki/install).
