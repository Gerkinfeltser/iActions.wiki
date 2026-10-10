# Setup & Installation

## Requirements

### Core
- **Skyrim SE/AE** — Exact candidate targets and compatibility limits are listed below
- **[SkyrimNet Beta 25 or newer](https://www.nexusmods.com/skyrimspecialedition/mods/112587)** and its requirements — **REQUIRED; earlier SkyrimNet versions are not supported**
- **[JContainers SE](https://www.nexusmods.com/skyrimspecialedition/mods/16495)** — Required for caching and storage
- **[PO3 Papyrus Extender](https://www.nexusmods.com/skyrimspecialedition/mods/22854)** — Required for inventory optimization
- **[Papyrus MessageBox](https://www.nexusmods.com/skyrimspecialedition/mods/83578)** — Required for dynamic NPC-name choice dialogs; not yet rebuilt for 1.7.x. On 1.7.x use the auto-give workaround below instead of installing an incompatible DLL.

### v0.6.7 compatibility candidate (unreleased)

This candidate is being prepared for Skyrim **1.5.97, 1.6.640, 1.6.1170, 1.7.99 and 1.7.104**. Compatibility is still being evaluated; **Skyrim VR is not supported**.

Install the SKSE and Address Library versions matching your Skyrim executable, plus a compatible SkyrimNet build and the dependencies above. Back up your save and co-save, and use a separate save when trying a release candidate.

Drinking, food requests, arrow extraction and sobering are now individual actions, without the former Food and Drink / Health and Recovery groups. **Replace the previous iActions mod folder rather than merging files**, so old category files cannot survive the update. Enable only one iActions copy.

### Temporary 1.7.x drink and food workaround

Before using player-supplied drinking or food requests, open the iActions MCM:

1. Under **Drunk Behavior**, turn **Auto-Take Alcohol ON**. If it is greyed out, enable **Require Alcohol in Inventory** first.
2. Under **Configuration**, turn **Auto-Give Food ON** and choose your **Auto-Give Max Food Items** limit.

Transfers then happen automatically without a choice/decline dialog. Keep both toggles enabled, including after an MCM reset. Normal NPC-owned drinking does not need auto-take; named-drink requests can check the player's inventory first, so keep it on for those too. The manual **Auto Give**, **Always Auto Give**, **Give (Choose)** and **Nope** dialogs require a compatible Papyrus MessageBox build and are unavailable on 1.7.x for now. Other dependencies still need to support your runtime; this workaround does not certify the full compatibility matrix.

### Animations
- **[Open Animation Replacer (OAR)](https://www.nexusmods.com/skyrimspecialedition/mods/92109)**
- **[Drunk Animations OAR](https://www.nexusmods.com/skyrimspecialedition/mods/62191)** — Main file required, "classic movement" optional

> Without OAR and drunk animations, NPCs will enter drunk states but won't display animations.

---

## Installation

### Fresh Install

1. Install all requirements listed above
2. Install the v0.6.7 candidate ZIP with your mod manager. The ESP, meshes, Scripts, SKSE, Source and `README-iActions.md` belong at the mod folder root, with no extra `iActions/` or `Data/` wrapper. Enable only one iActions copy.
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

> **SkyrimNet Beta 25 or newer is required for iActions v0.6.7.** Match SKSE and Address Library to your Skyrim executable before launching the game.
>
> **Upgrading from v0.6.5 or v0.6.6 does not require MCM uninstall preparation or a clean-save migration. Replace the previous mod folder rather than merging files.** For v0.6.5 upgrades, the external bundle uses plugin id `phospheneoverdrive.iactions` and snake_case action names: review plugin settings and reapply settings stored under old action names. The wake-up event is distributed by a separate plugin.

### From v0.6.5 or v0.6.6 to v0.6.7

1. Install or update to **SkyrimNet Beta 25 or newer**
2. Replace the previous iActions mod folder to remove obsolete category files; enable only one copy. No MCM uninstall preparation or clean-save migration is required.
3. Review SkyrimNet plugin settings; when upgrading from v0.6.5, reapply settings stored under old action names.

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

### From v0.5.7 to v0.6.7

1. Install [Papyrus MessageBox](https://www.nexusmods.com/skyrimspecialedition/mods/83578) for choice dialogs only on runtimes it supports; on 1.7.x follow the auto-give workaround above.
2. Install or update to SkyrimNet Beta 25 or newer, then replace the previous iActions mod folder rather than merging files — no clean-save migration needed

### From v0.6.0 to v0.6.7

1. Install or update to SkyrimNet Beta 25 or newer, then replace the previous iActions mod folder rather than merging files — no clean-save migration needed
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
