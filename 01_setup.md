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

### Drunk Animation System
The mod uses a dummy spell (`iActions_DrunkSpell`) as a condition for OAR drunk animations:
- **When Applied**: NPCs at "Drunk" level and above (rank ÷ PointsPerLevel > 0)
- **Effect**: Triggers OAR drunk animations via conditional system
- **Required**: Must be properly configured in ESP for animations to work
- **No Gameplay Effect**: The spell itself has no magicka cost or duration - it's purely for OAR detection

## Installation

1. Install all requirements listed above
2. Install SkyrimNet_iActions with your mod manager
3. **Load Order (Critical)**: Place `SkyrimNet_iActions.esp` **AFTER** the OAR drunk animation mod in your mod manager
   - This ensures the included OAR config override applies the faction condition to drunk animations
   - In MO2, drag SkyrimNet_iActions below "Drunk or drugged animations OAR" in the left pane
4. Enable `SkyrimNet_iActions.esp`

### About the Included Prompt File

This mod includes a **custom SkyrimNet prompt file** that automatically integrates drunk states into the AI's understanding of NPCs:

- **Location**: `SKSE/Plugins/SkyrimNet/prompts/submodules/character_bio/1020_iaction_drunk.prompt`
- **What it does**: Injects intoxication level into NPC character bios. When "Require Alcohol" is enabled, also shows whether the NPC has alcohol in their inventory
- **No setup required**: Automatically loaded by SkyrimNet on game start
- **How it works**: The LLM sees descriptions like "Lyne is plastered - heavily drunk, very unsteady" and "Lyne has no alcoholic beverages on hand" to naturally incorporate drinking behavior into dialogue
- **Context-aware**: Only shows alcohol inventory status when it matters (when RequireAlcohol is enabled)

For technical details about the prompt system and how it affects AI behavior, see the [User Guide](02_userdoc.md#enhanced-llm-integration).

---

## First-Time Configuration

After installation, access the MCM menu:
1. Open Skyrim and access the MCM through SkyUI
2. Navigate to "SkyrimNet iActions [Drunk+]"
   - **Note**: The MCM menu may take a few/several/many seconds to appear on first startup
   - **If the menu doesn't appear**: Open console (`~` key) and run:
     ```
     setstage SKI_ConfigManagerInstance 1
     ```
     Then close console, wait a few seconds, and reopen MCM menu
3. Review settings in both "Drunk Behavior" and "Configuration" pages
4. Adjust settings to your preference (all changes apply immediately)

## Safe Uninstallation

⚠️ **IMPORTANT**: This mod uses StorageUtil to track drunk NPCs across your save. Always run cleanup before disabling the mod, or NPCs may remain permanently stuck in drunk animations.

**Both methods below provide complete cleanup.** Choose whichever is more convenient for you.

---

### Method 1: MCM (Recommended)

**Why recommended:** Most convenient for typical gameplay situations.

1. Open MCM menu in-game
2. Navigate to "SkyrimNet iActions [Drunk+]" → "Configuration" page
3. Click "Prepare for Uninstall" → Confirm with "Yes"
4. Wait for confirmation: "Uninstall complete. Save your game, exit Skyrim completely, then disable the mod ESP in MO2."
5. **Save your game**
6. **Exit Skyrim completely** (to desktop)
7. Disable `SkyrimNet_iActions.esp` in your mod manager

---

### Method 2: WebUI (Alternative)

**When to use:** 
- If MCM is broken or inaccessible
- When upgrading from 0.3.0 and MCM pages appear blank
- If you prefer the WebUI for debugging

**⚠️ CRITICAL:** Use the NEW `WebUI_PrepareForUninstall()` function (added in v0.4.0). This provides the same complete cleanup as MCM.

**WebUI Access Steps:**
1. Open SkyrimNet's WebUI **Game Data Explorer** interface
2. Click the **📜 Quests** button
3. Find **"iActions MCM"** and click the **🔍 View Scripts** button
4. Click the **"iActions_MCM"** entry to expand it
5. Find **"WebUI_PrepareForUninstall"** and click the green **"Execute Function"** button
6. Refocus Skyrim and wait for notification: **"[iAct] Uninstall complete. Save your game, exit Skyrim, then disable the mod."**
7. **Save your game**
8. **Exit Skyrim completely** (to desktop)
9. Disable `SkyrimNet_iActions.esp` in your mod manager

**DO NOT use the old WebUI method** (calling `PrepareForUninstall()` directly on DrunkSystem script). That method is incomplete and deprecated.

---

### What Gets Cleaned Up (Both Methods)

- ✅ All drunk NPCs sobered
- ✅ All inventory transfer snapshots cleared
- ✅ All StorageUtil tracking data removed
- ✅ All hotkey registrations unregistered
- ✅ All SkyrimNet action cooldowns cleared
- ✅ All quests stopped (Main, MCM, Bootstrap)
- ✅ All script instances shut down

---

### Troubleshooting Uninstall Issues

**If MCM method fails:**
- Try the WebUI method instead
- Or: Reinstall the mod, run uninstall again, then disable

**If WebUI method fails:**
- Try the MCM method instead
- Check that you're calling `WebUI_PrepareForUninstall()` on the `iActions_MCM` script (NOT on DrunkSystem)

**If you disabled the mod WITHOUT running uninstall first:**
1. Re-enable the mod
2. Load your most recent save from before you disabled it
3. Run uninstall via MCM or WebUI
4. Save your game
5. Exit Skyrim completely
6. Now disable the mod properly

---

### Upgrading from v0.3.0 with Broken MCM

**Symptom:** After upgrading to 0.4.0, MCM entry appears but pages are blank (or show old 0.3.0 labels).

**Root Cause:** 0.3.0 lacks the comprehensive `WebUI_PrepareForUninstall()` function, but 0.4.0 has it.

**Recommended Solution: Use 0.4.0's WebUI Uninstall**

1. **With 0.4.0 enabled**, access SkyrimNet's WebUI Game Data Explorer
2. Follow Method 2 instructions above to run `WebUI_PrepareForUninstall()`
3. Wait for notification: **"[iAct] Uninstall complete. Save your game, exit Skyrim, then disable the mod."**
4. **Save your game**
5. **Exit Skyrim completely** (to desktop)
6. **Disable `SkyrimNet_iActions.esp`** in your mod manager
7. **Start Skyrim**, load your last save
8. **(Optional)** Open console (`~`) and run: `setstage SKI_ConfigManagerInstance 1`
   - This command refreshes MCM and can help clear old menu entries
   - Useful for the impatient, but not strictly required
9. **Save your game**
10. **Exit Skyrim completely** again
11. **Enable `SkyrimNet_iActions.esp`** in your mod manager
12. **Start Skyrim**, load your most recent save
13. Wait a few seconds - MCM should populate correctly
14. **(Optional)** If MCM still doesn't appear, run `setstage SKI_ConfigManagerInstance 1` again

**Alternative: Revert to 0.3.0 (Fallback Method)**

If you prefer not to use WebUI:
1. Disable 0.4.0 and re-enable 0.3.0
2. Use MCM uninstall in 0.3.0 (less comprehensive, but works)
3. Save, exit Skyrim, disable mod
4. Load save, save again, exit Skyrim
5. Enable 0.4.0 and load save

**Why 0.4.0's WebUI method is better:** The old 0.3.0 version doesn't have the full cleanup routine, so using 0.4.0's own uninstall function is actually cleaner and more thorough.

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

### Force Push Keybind (In-Game Testing)
Access via MCM → "SkyrimNet iActions [Drunk+]" → "Configuration" page → "Keybindings":
- **Force Push Key** - Unbound by default
  - **Primary Function**: Pushes objects/NPCs under your crosshair when pressed
  - **Debug Function**: When "Enable Debug Notifications" is ON, also shows drunk levels of NPCs you target
  - Useful for quickly testing drunk NPC interactions or checking NPC drunk status in real-time
  - **Dev note**: The mod author uses Middle Mouse Button (MMB) for this, but bind it to whatever works for you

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
