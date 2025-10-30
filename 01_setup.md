# SkyrimNet iActions - Setup & Installation

## Requirements

### Core Requirements
- **Skyrim SE/AE** (tested on 1.6.1170)
- **SkyrimNet** (& its requirements)

### Animation Requirements
- **Open Animation Replacer (OAR)**
- **[Drunk or drugged animations OAR](https://www.nexusmods.com/skyrimspecialedition/mods/62191)** - Required files:
  - Main file: **"Drunk animations"**
  - Optional: **"Drunk animations classic movement"** (adds more exaggerated sway, but has foot sliding issues)

**Note**: Without OAR and the drunk animation mod, NPCs will enter drunk faction but won't display animations. A legacy idle-based fallback exists but is disabled by default.

## Installation

1. Install all requirements listed above
2. Install SkyrimNet_iActions with your mod manager
3. **Load Order (Critical)**: Place `SkyrimNet_iActions.esp` **AFTER** the OAR drunk animation mod in your mod manager
   - This ensures the included OAR config override applies the faction condition to drunk animations
   - In MO2, drag SkyrimNet_iActions below "Drunk or drugged animations OAR" in the left pane
4. Enable `SkyrimNet_iActions.esp`

## First-Time Configuration

After installation, access the MCM menu:
1. Open Skyrim and access the MCM through SkyUI
2. Navigate to "SkyrimNet iActions [Drunk+]"
   - **Note**: The MCM menu may take a few seconds to appear on first startup
   - **If the menu doesn't appear**: Open console (`~` key) and run:
     ```
     setstage SKI_ConfigManagerInstance 1
     ```
     Then close console, wait a few seconds, and reopen MCM menu
3. Review settings in both "Drunk Behavior" and "Configuration" pages
4. Adjust settings to your preference (all changes apply immediately)

## Safe Uninstallation

⚠️ **IMPORTANT**: This mod uses StorageUtil to track drunk NPCs across your save. Always run cleanup before disabling the mod, or NPCs may remain permanently stuck in drunk animations.

**Choose ONE method below** - both achieve the same result:

### Method 1: MCM (Recommended)
1. Open MCM menu in-game
2. Navigate to "SkyrimNet iActions [Drunk+]" → "Configuration" page
3. Click "Prepare for Uninstall" → Confirm with "Yes"
4. Wait for confirmation: "Uninstall preparation complete. Save your game, then disable the mod."
5. Save your game
6. Disable `SkyrimNet_iActions.esp` in your mod manager

### Method 2: WebUI (Alternative)
Use this method if MCM is unavailable or broken:

1. Open SkyrimNet's WebUI **Game Data Explorer** interface
2. Click the **📜 Quests** button
3. Find **"iActions for SkyrimNet (Drunk & Misc)"** and click the **🔍 View Scripts** button
4. Click the **"iActions_DrunkSystem"** entry to expand it
5. Find **"_PrepareForUninstall"** and click the green **"Execute Function"** button
6. Refocus Skyrim and wait for confirmation: **"iActions: Uninstall cleanup complete. Safe to disable mod."**
7. Save your game
8. Disable `SkyrimNet_iActions.esp` in your mod manager

## Post-Uninstall: Expected Warnings

### You WILL See These Warnings - This is NORMAL

After properly uninstalling the mod, you will see these warnings **every time you load your save**:

```
Cannot open store for class "iActions_DrunkSystem", missing file?
warning: Unable to get type iActions_DrunkSystem referenced by the save game.
Cannot open store for class "iActions_BootstrapAlias", missing file?
warning: Unable to get type iActions_BootstrapAlias referenced by the save game.
Cannot open store for class "iActions_Lib", missing file?
warning: Unable to get type iActions_Lib referenced by the save game.
Cannot open store for class "iActions_MCM", missing file?
warning: Unable to get type iActions_MCM referenced by the save game.
Cannot open store for class "iActions_Decorators", missing file?
warning: Unable to get type iActions_Decorators referenced by the save game.
warning: Could not find type iActions_XXX in the type table in save
```

### ✅ These Warnings Are Completely Safe

**DO NOT PANIC.** These warnings are:

- ✅ **Expected behavior** - They appear with every script-based Skyrim mod after uninstall
- ✅ **Completely harmless** - They do NOT cause crashes, gameplay issues, or save corruption
- ✅ **Not a bug** - This is how Skyrim's save file system works
- ✅ **Permanent** - They will appear forever on saves that once had the mod installed
- ✅ **Evidence of proper cleanup** - The uninstall function DID work correctly

### Why This Happens

**Script references are permanently baked into Skyrim save files:**

1. When you install a mod with scripts, Skyrim writes those script class definitions into your save file's internal type table
2. This type table is **permanent** and cannot be modified by the game engine
3. Even after perfect uninstallation, these references remain in the save file forever
4. Skyrim sees the references but can't find the script files (because you uninstalled), so it warns you
5. **Saving multiple times will NOT remove these warnings** - they are part of the save file structure

Think of it like this: Your save remembers "there used to be scripts here," but the scripts are gone. Skyrim just politely mentions this each time you load.

### What Actually Got Cleaned Up

The "Prepare for Uninstall" function properly cleaned up:

- ✅ All drunk NPCs were sobered
- ✅ All active script instances were stopped
- ✅ All quests were shut down
- ✅ All faction memberships were cleared
- ✅ All runtime data was deleted

**Only the script class definitions remain referenced** - these are harmless metadata entries.

### Your Options

**Option 1: Ignore the Warnings (Recommended)**
- Continue playing normally
- The warnings only appear in Papyrus logs (most players never see them)
- Zero impact on gameplay, performance, or stability
- This is what 99% of Skyrim modders do

**Option 2: Use Fallrim Tools (Advanced Users Only)**
- Tool: [Fallrim Tools (ReSaver)](https://www.nexusmods.com/skyrimspecialedition/mods/5031)
- Can remove orphaned script class references from save files
- ⚠️ **Use at your own risk** - always backup saves first
- ⚠️ **May cause issues** with other mods or save stability
- ⚠️ **Not necessary** - the warnings are harmless

**Option 3: Start a New Game (Completely Unnecessary)**
- The only way to get a save 100% free of these references
- Not recommended - the warnings don't justify starting over
- Only consider if you want a completely pristine save for other reasons

### This Affects ALL Skyrim Mods

This is not unique to SkyrimNet iActions:

- **Every script-based mod** leaves these references after uninstall
- Skyrim Special Edition, Fallout 4, and other Creation Engine games all work this way
- It's a fundamental limitation of Bethesda's save file format
- No mod author can prevent this - it's engine-level behavior

### Troubleshooting Uninstall Issues

**If you see "ERROR - Quest None" during uninstall:**
- The BootstrapQuest property wasn't set up correctly
- Solution: Use the WebUI uninstall method instead

**If you see "ERROR - Script Not Found" during uninstall:**
- The BootstrapAlias doesn't have the script attached properly
- Solution: Try reinstalling the mod, run uninstall again, then disable
- Alternative: Use WebUI uninstall method

**If you disabled the mod WITHOUT running uninstall first:**
1. Re-enable the mod
2. Load your most recent save from before you disabled it
3. Run "Prepare for Uninstall" via MCM or WebUI
4. Save your game
5. Now disable the mod properly

### Summary

**Key Takeaways:**
- 📌 The warnings after uninstall are **completely normal and safe**
- 📌 They appear with **every script-based Skyrim mod** - not just this one
- 📌 Your game is **not broken** - this is expected Skyrim behavior
- 📌 The uninstall **DID work correctly** - all active data was cleaned up
- 📌 You can **safely ignore** these warnings and continue playing
- 📌 **No action is required** on your part

---

## Debug Functions

### MCM Access (Easier Method)
Access via MCM → "SkyrimNet iActions [Drunk+]" → "Configuration" page:
- **List All Drunk NPCs** - Shows all currently drunk NPCs with their levels
- **Clear All Drunk NPCs** - Emergency cleanup, removes ALL drunk NPCs immediately (requires confirmation)
- **Scan & Fix Orphaned Drunks** - Finds and fixes NPCs stuck in drunk faction

### WebUI Access (Alternative Method)
You can also use the WebUI to call these functions for debugging:
- **ListDrunkMembersNotify** - Shows all currently drunk NPCs with their levels
- **ClearAllDrunkMembersNotify** - Emergency cleanup, removes ALL drunk NPCs immediately
- **ScanAndFixOrphanedDrunksNotify** - Finds and fixes NPCs stuck in drunk faction

## v0.4.0 Migration Notes

### MCM Menu Changes
- **v0.3.0**: Core Settings, Maintenance
- **v0.4.0**: Drunk Behavior, Configuration (includes maintenance functions)

If you experience MCM menu issues after upgrading:
1. Use the "Prepare for Uninstall" function in v0.3.0 before upgrading
2. Or use the WebUI uninstall method
3. Install v0.4.0 on a clean save

### Default Setting Changes
- **Auto-Take Alcohol**: Now defaults to **OFF** (was ON in earlier development)
- **Cooldowns**: Increased from 15 seconds to 20 seconds for all major actions
- **Terminology**: "Booze" changed to "Alcohol" throughout the interface

### Upgrading from v0.1.0 or earlier
The OnInit function automatically scans for and fixes "orphaned" drunk NPCs from previous versions, adding them back to the tracking system. No manual intervention needed.

For additional troubleshooting, see the [Reference](05_reference.md) page for known issues and solutions.
