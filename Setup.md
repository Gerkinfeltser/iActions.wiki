# Setup & Installation

## Requirements

### Core
- **Skyrim SE/AE** (released v0.6.6 baseline: 1.6.1170 tested; candidate targets listed below)
- **[SkyrimNet Beta 25 or newer](https://www.nexusmods.com/skyrimspecialedition/mods/112587)** and its requirements — **REQUIRED; earlier SkyrimNet versions are not supported**
- **[JContainers SE](https://www.nexusmods.com/skyrimspecialedition/mods/16495)** — Required for caching and storage
- **[PO3 Papyrus Extender](https://www.nexusmods.com/skyrimspecialedition/mods/22854)** — Required for inventory optimization
- **[Papyrus MessageBox](https://www.nexusmods.com/skyrimspecialedition/mods/83578)** — Required for dynamic NPC-name dialogs

### v0.6.7 compatibility candidate (unreleased)

Intended runtime targets: **1.5.97.0, 1.6.640.0, 1.6.1170.0, 1.7.99.0 and 1.7.104.0**. The candidate uses a pinned MinLL/CommonLibVR source build with SE/AE support and the audited non-VR virtual-layout correction. VR and other patches are not claimed.

Each runtime needs its matching SKSE and Address Library plus compatible SkyrimNet and the full iActions requirements above. An ADT RC2 drinking/intoxication smoke test passed on 2026-10-07 (details below); full per-runtime acceptance remains incomplete. A successful native build or one drinking scenario does not establish compatibility across the target matrix. Keep the released 0.6.6 instructions below as historical upgrade guidance, and use a separate test profile with rollback saves for candidate testing.

RC2 exposes drink, food, arrow-extraction and sobering actions directly, without the former `food_and_drink` / `health_and_recovery` categories. Replace the previous iActions mod folder rather than merging RC2 into it, and disable competing iActions copies/development overrides; otherwise old category YAMLs can survive the update.

#### Observed RC2 test — 2026-10-07

The user confirmed drinking worked in ADT. Indexed archive `SkyrimNetOutput_ADT_2026-10-07_23-23-36-300_b0f6f5cb.zip`, snapshot `b0f6f5cb-02e1-409b-b8d3-abeb489e89f0`, covers the operational session from 18:19:48.999 to 18:22:04.602 local wall time:

- **Direct exposure and dispatch:** `drink_alcohol` appears individually in Brenuin's eligible action list (`SkyrimNet.log:6539`); the Nord Mead request is parsed, queued and dispatched at 18:20:35 (`:6924-6927,7008-7011`).
- **Completed gameplay effect:** Nord Mead is unavailable; the existing player-sharing path selects Ale, and at 18:20:46 Papyrus reports “Brenuin drinks. They are now buzzed (0 left)” (`Papyrus.0.log:490-501`).
- **Second attempt:** An Alto Wine request is dispatched at 18:21:59 and falls back to Ale at 18:22:01 (`SkyrimNet.log:12868-12871`; `Papyrus.0.log:599-606`); completion is outside the captured window.
- **Remaining checks:** Sobering, save/reload, native FormList/NPC inventory payload correctness and depletion cases, exact loaded executable/DLL identity, and the other intended runtimes remain unverified. Prior inspection identified ADT's executable resource as 1.6.1170.0; that does not independently prove the executable or VFS-winning DLL used by this archived session.



### Animations
- **[Open Animation Replacer (OAR)](https://www.nexusmods.com/skyrimspecialedition/mods/92109)**
- **[Drunk Animations OAR](https://www.nexusmods.com/skyrimspecialedition/mods/62191)** — Main file required, "classic movement" optional

> Without OAR and drunk animations, NPCs will enter drunk states but won't display animations.

---

## Installation

### Fresh Install

1. Install all requirements listed above
2. Install iActions with your mod manager
3. **Load Order**: Place `iActions.esp` **AFTER** the OAR drunk animation mod
   - In MO2: drag iActions below "Drunk or drugged animations OAR" in left pane
4. Enable `iActions.esp`
5. Launch game, configure in MCM

### First Launch

The MCM menu may take a few seconds to appear. If it doesn't show:
```
setstage SKI_ConfigManagerInstance 1
```

---

## Upgrading

> **SkyrimNet Beta 25 or newer is required for iActions v0.6.6.** Install or update SkyrimNet before launching the game.
>
> **Upgrading from iActions v0.6.5 does not require a clean install.** The save is compatible, but the external bundle now uses plugin id `phospheneoverdrive.iactions` and snake_case action names. Review plugin enablement, priority, Hub association, and overlay relationships after upgrading; reapply settings stored under the old action names. The wake-up event is now distributed by a separate plugin.

### From v0.6.5 to v0.6.6 (Safe update)

1. Install or update to **SkyrimNet Beta 25 or newer**
2. Update iActions normally — **no clean install or uninstall preparation is required**
3. Review SkyrimNet plugin settings affected by the bundle and action-name migration described above

### From v0.4.x (Clean migration required)

The v0.5.0 ESL conversion requires a clean migration from v0.4.x:

1. Open MCM → Configuration → "Prepare for Uninstall" → Confirm
2. Save game, exit to desktop
3. Disable old mod in mod manager
4. Load save, save again, exit
5. Install new version, enable mod
6. Load save — MCM should register automatically

### From v0.3.0 (No MCM uninstall)

1. Use SkyrimNet WebUI: Run `WebUI_PrepareForUninstall()` on `iActions_MCM` script
2. Save, exit, disable mod, load, save
3. Install new version, enable, load

### From v0.5.7 to v0.6.x (Safe update)

1. Install [Papyrus MessageBox](https://www.nexusmods.com/skyrimspecialedition/mods/83578) if not already installed
2. Update iActions normally — save compatible, no migration needed

### From v0.6.0 to v0.6.5 (Safe update)

1. Update iActions normally — save compatible, no migration needed
2. Optional: edit `SKSE/Plugins/iActions/extra_alcohol.json` to add mod-specific drinks

---

## Uninstalling

> **Always run cleanup before disabling** — NPCs may get stuck in drunk animations otherwise.

### MCM Method (Recommended)

1. MCM → Configuration → "Prepare for Uninstall" → Confirm
2. Wait for notification, save game
3. Exit Skyrim completely
4. Disable `iActions.esp` in mod manager

### WebUI Method (Alternative)

Use if MCM is broken or inaccessible:

1. SkyrimNet WebUI → Game Data Explorer → Quests
2. Find "iActions MCM" → View Scripts → "iActions_MCM"
3. Execute `WebUI_PrepareForUninstall`
4. Save, exit, disable mod

### What Gets Cleaned Up

- All drunk NPCs sobered
- All inventory snapshots cleared
- All StorageUtil tracking removed
- All hotkeys unregistered
- All quests stopped

---

## Post-Uninstall Warnings

After uninstalling, you'll see warnings like:
```
Cannot open store for class "iActions_DrunkSystem", missing file?
```

**These are normal and harmless.** They appear with every script-based mod after uninstall. The warnings:
- Don't cause crashes or save corruption
- Will appear on every load (permanent in save file)
- Indicate the uninstall worked correctly

---

## Load Order

**Simple rule:** Load iActions **after** any OAR drunk animation mods.

This ensures the included OAR config override applies correctly to enable faction-based animation conditions.

---

## MCM Settings Reference

### v0.6.0 New Settings

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| **Auto-Give Food** | On/Off | Off | Automatically give food without dialog |
| **Auto-Give Max Food Items** | 1-20 | 5 | Max items per food transfer |
| **Food Preference Order** | 4 options | Large > Medium > Small | Which food tier to give first |
| **Receive Food Cooldown** | 1-300s | 20s | Seconds between food requests |

### v0.5.7 New Setting

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| **PointsPerSleepHour** | 0-100 | 4 | Controls how many drunk points NPCs lose per hour of sleep. Set to 0 to disable sleep sobering. Example: 8 hours sleep × 4 points/hour = 32 points lost. |

For all other MCM settings, see the **[Guide](Guide)**.
