# Setup & Installation

## Requirements

### Core
- **Skyrim SE/AE or VR** — Runtime compatibility notes are below
- **[SkyrimNet](https://www.nexusmods.com/skyrimspecialedition/mods/198346)** and its requirements — **REQUIRED**
- **SKSE64 or SKSEVR** and the matching Address Library for your runtime
- **[JContainers SE](https://www.nexusmods.com/skyrimspecialedition/mods/16495)** or its VR build — Required for caching and storage
- **[PO3 Papyrus Extender](https://www.nexusmods.com/skyrimspecialedition/mods/22854)** or Papyrus Extender VR — Required for inventory optimization
- **[SkyUI SE](https://www.nexusmods.com/skyrimspecialedition/mods/12604) or SkyUI VR** — Required for the MCM
- **[PapyrusUtil SE](https://www.nexusmods.com/skyrimspecialedition/mods/13048)** or its VR build — Required for storage and NPC scans (SkyrimNet also requires it)
- **A request prompt, one of:**
  - **[Magelight UI](https://www.nexusmods.com/skyrimspecialedition/mods/193303)** 1.6.0 or newer — recommended; drink and food requests use the iActions prompt. Works on 1.7.x; tested on 1.6.1170 and 1.7.104, untested on VR. SeverActions includes a copy
  - **[Papyrus MessageBox](https://www.nexusmods.com/skyrimspecialedition/mods/83578)** — older and expected to be dropped in a later version; v1.0.0 worked on VR; on 1.7.104 add the community [PapyrusMessageBox-1.7.104](https://www.nexusmods.com/skyrimspecialedition/mods/193932) build
  - With neither, use the MCM workaround below
- **[Keyword Item Distributor](https://www.nexusmods.com/skyrimspecialedition/mods/55728)** — OPTIONAL; to tag mod drinks with the keyword `iActions_Alcohol` (with [Object Categorization Framework](https://www.nexusmods.com/skyrimspecialedition/mods/81469), one line covers its alcohol: see [Custom Drinks](Guide#custom-drinks))

### v0.7.0 compatibility and limitations

One native DLL supports Skyrim SE/AE and VR. 0.7.0 (DLL and drink changes) was tested on Skyrim 1.6.1170 and 1.7.104; VR 1.4.15 was tested with the 0.6.8 build; 0.7.0 is untested on VR. Expected to work on 1.5.97, 1.6.640 and 1.7.99 via Address Library, but untested.

Match SKSE64/SKSEVR and Address Library to your Skyrim executable, and use compatible builds of SkyrimNet and the dependencies above. Back up your save and co-save, and use a separate save when trying the update.

Drinking, food requests, arrow extraction and sobering are individual actions, without the former Food and Drink / Health and Recovery groups. **Replace the previous iActions mod folder rather than merging files**, so old category files cannot survive the update. Enable only one iActions copy.


### No request prompt? MCM workaround

With neither Magelight UI nor Papyrus MessageBox (on 1.7.104 it needs a community build), open the iActions MCM before using player-supplied drinking or food requests:

1. Under **Drunk Behavior**, turn **Auto-Take Alcohol ON**. If it is greyed out, enable **Require Alcohol in Inventory** first.
2. Under **Configuration**, turn **Auto-Give Food ON** and choose your **Auto-Give Max Food Items** limit.

With a prompt installed, this workaround is optional, for players who prefer not to be asked. Other dependencies still need to support your runtime; this workaround does not certify the full compatibility matrix.

### Optional animations
- **[Open Animation Replacer (OAR)](https://www.nexusmods.com/skyrimspecialedition/mods/92109)** — OPTIONAL; supports VR. iActions includes a drunk-animation configuration adapted from samuelga24's Drunk or drugged animations OAR.
- **[Drunk or drugged animations OAR](https://www.nexusmods.com/skyrimspecialedition/mods/62191)** by samuelga24 — OPTIONAL separate animation download; assets are not included.

Load iActions after the optional animation mod.

> Animation credit: samuelga24. No permission to redistribute or modify the separately downloaded animation assets is implied.

---

## Installation

### Fresh Install

1. Install all requirements listed above.
2. Install the v0.7.0 ZIP from [iActions on Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/198692) with your mod manager. The ESP, Magelight, meshes, Scripts, SKSE, Source and `README-iActions.md` belong at the mod folder root, with no extra `iActions/` or `Data/` wrapper. Enable only one iActions copy.
3. If using the optional animation mod, load `iActions.esp` **AFTER** it.
   - In MO2, drag iActions below "Drunk or drugged animations OAR" in the left pane, if installed.
4. Enable `iActions.esp`
5. Launch game, configure in MCM

### First Launch

The MCM menu may take a few seconds to appear. If it doesn't show:
```
setstage SKI_ConfigManagerInstance 1
```

---

## Upgrading

> **SkyrimNet is required for iActions v0.7.0.** Match SKSE64/SKSEVR and Address Library to your Skyrim executable before launching the game.
>
> **Upgrading from v0.6.7 does not require a clean-save migration. Replace the previous mod folder rather than merging files.**

### From v0.6.7 (or the 0.6.8 candidate) to v0.7.0

1. Install or update to **SkyrimNet**
2. Replace the previous iActions mod folder; enable only one copy. No clean-save migration is required.
3. No MCM uninstall preparation is required. The new MCM options (NPC Drinks on the House, Short-Lived Drink Events) start off.

### Historical v0.6.5/v0.6.6 to v0.6.7 notes

Upgrading from v0.6.5 or v0.6.6 did not require MCM uninstall preparation or a clean-save migration. For v0.6.5 upgrades, the external bundle uses plugin id `phospheneoverdrive.iactions` and snake_case action names: review plugin settings and reapply settings stored under old action names. The wake-up event is distributed by a separate plugin.

### From v0.6.5 or v0.6.6 to v0.6.7

1. Install or update to **SkyrimNet**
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

### From v0.5.7 to v0.7.0

1. Install Magelight UI (or Papyrus MessageBox where available) for request prompts; with neither, follow the MCM workaround above.
2. Install or update to SkyrimNet, then replace the previous iActions mod folder rather than merging files — no clean-save migration needed

### From v0.6.0 to v0.7.0

1. Install or update to SkyrimNet, then replace the previous iActions mod folder rather than merging files — no clean-save migration needed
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

Warnings like this can appear after uninstalling a script-based mod. Their effects depend on the save and mod state; their presence is not proof that uninstall cleanup completed safely.

---

## Load Order

If using the optional OAR animation mod, load iActions **after** it.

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
| **PointsPerSleepHour** | 0-40 | 4 | Controls how many drunk points NPCs lose per hour of sleep. Set to 0 to disable sleep sobering. Example: 8 hours sleep × 4 points/hour = 32 points lost. |

For all other MCM settings, see the **[Guide](Guide)**.
