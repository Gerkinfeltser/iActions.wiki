# iActions - Setup & Installation (v0.5.0)

## Requirements

### Core Requirements
- **Skyrim SE/AE** (tested on 1.6.1170)
- **SkyrimNet** (& its requirements)
- **JContainers SE** - Required for optimized cache system and JDB storage
- **powerofthree's Papyrus Extender** (PO3_SKSEFunctions) - Required for inventory optimization

### Animation Requirements
- **Open Animation Replacer (OAR)**
- **[Drunk or drugged animations OAR](https://www.nexusmods.com/skyrimspecialedition/mods/62191)** - Required files:
  - Main file: **"Drunk animations"**
  - Optional: **"Drunk animations classic movement"** (adds more exaggerated sway, but has foot sliding issues)

**Note**: Without OAR and the drunk animation mod, NPCs will enter drunk faction but won't display animations. A legacy idle-based fallback exists but is disabled by default.

### Drunk Animation System
The mod uses a dummy spell (`iActions_DrunkSpell`) as a condition for OAR drunk animations:
- **When Applied**: NPCs at "Drunk" level and above (categories 2-4)
- **Effect**: Triggers OAR drunk animations via conditional system
- **Required**: Must be properly configured in ESL for animations to work
- **No Gameplay Effect**: The spell itself has no magicka cost or duration - it's purely for OAR detection
- **FormID Note**: Due to ESL conversion in v0.5.0, the spell FormID has changed (now uses ESL format)

## Installation

### Fresh Installation (New Users)

1. Install all requirements listed above
2. Install iActions with your mod manager
3. **Load Order (Critical)**: Place `iActions.esp` **AFTER** the OAR drunk animation mod in your mod manager
   - This ensures the included OAR config override applies the faction condition to drunk animations
   - In MO2, drag iActions below "Drunk or drugged animations OAR" in the left pane
4. Enable `iActions.esp`

### Upgrading from v0.4.0 or Earlier

> ## ⚠️ **CRITICAL: Clean Migration Required**
> v0.5.0 converts the mod from ESP to ESL format. This requires a **complete clean uninstall** of the old version before installing v0.5.0. Direct upgrades are **not supported** and will cause issues.

**Migration Process:**

1. **Prepare Old Version for Removal**
   - Open MCM menu → "SkyrimNet iActions [Drunk+]" → "Configuration" page
   - Click "Prepare for Uninstall" → Confirm with "Yes"
   - Wait for confirmation: "Uninstall complete. Save your game, exit Skyrim completely, then disable the mod ESP in MO2."

2. **Remove Old Version**
   - **Save your game**
   - **Exit Skyrim completely** (to desktop)
   - Disable the old `SkyrimNet_iActions.esp` in your mod manager
   - (Optional) Uninstall the old mod completely

3. **Clean the Save**
   - Start Skyrim, load your most recent save
   - You will see warnings about missing scripts - **this is normal and expected** (see Post-Uninstall section)
   - Save your game again
   - Exit Skyrim completely

4. **Install v0.5.0**
   - Install the new iActions v0.5.0 with your mod manager
   - Enable `iActions.esp`
   - Ensure load order: Place AFTER OAR drunk animations mod

5. **Initialize New Version**
   - Start Skyrim, load your save
   - **Note**: MCM menu may take a moment to register on first install
   - **If MCM doesn't appear**: Open console (`~` key) and run:
     ```
     setstage SKI_ConfigManagerInstance 1
     ```
   - Configure settings as desired in the new MCM menu

### Upgrading from v0.3.0 with Broken MCM

**Symptom:** After upgrading to 0.4.0, MCM entry appears but pages are blank (or show old 0.3.0 labels).

**Recommended Solution: Use 0.4.0's WebUI Uninstall First**

1. **With 0.4.0 enabled**, access SkyrimNet's WebUI Game Data Explorer
2. Click the **📜 Quests** button
3. Find **"iActions MCM"** and click the **🔍 View Scripts** button
4. Click the **"iActions_MCM"** entry to expand it
5. Find **"WebUI_PrepareForUninstall"** and click the green **"Execute Function"** button
6. Wait for notification: **"[iAct] Uninstall complete. Save your game, exit Skyrim, then disable the mod."**
7. **Save your game** → **Exit Skyrim completely** → **Disable mod**
8. **Start Skyrim**, load your last save
9. (Optional) Open console (`~`) and run: `setstage SKI_ConfigManagerInstance 1`
10. **Save your game** → **Exit Skyrim completely**
11. Follow the v0.5.0 installation steps above

**Alternative: Revert to 0.3.0 (Fallback Method)**

If you prefer not to use WebUI:
1. Disable 0.4.0 and re-enable 0.3.0
2. Use MCM uninstall in 0.3.0
3. Save, exit Skyrim, disable mod
4. Load save, save again, exit Skyrim
5. Follow the v0.5.0 installation steps above

---

### About the Included Prompt File

This mod includes a **custom SkyrimNet prompt file** that automatically integrates drunk states into the AI's understanding of NPCs:

- **Location**: `SKSE/Plugins/SkyrimNet/prompts/submodules/character_bio/0405_iaction_drunk.prompt`
- **Changed in v0.5.0**: Renamed from `1020_iaction_drunk.prompt` to `0405_iaction_drunk.prompt`
  - **Impact**: Drunk character information now appears slightly earlier (& hopefully more sensibly) in the text prompt sent to the LLM
  - **Result**: Better context positioning for more consistent drink related roleplay responses
- **What it does**: Injects intoxication level into NPC character bios using the new 5-tier system. When "Require Alcohol" is enabled, also shows whether the NPC has alcohol in their inventory
- **No setup required**: Automatically loaded by SkyrimNet on game start
- **How it works**: The LLM sees descriptions like "Lyne is plastered - heavily drunk, very unsteady" and "Lyne has no alcoholic beverages on hand" to naturally incorporate drinking behavior into dialogue
- **Context-aware**: Only shows alcohol inventory status when it matters (when RequireAlcohol is enabled)

For technical details about the prompt system and how it affects AI behavior, see the [User Guide](02_userdoc.md#enhanced-llm-integration).

---

## First-Time Configuration

After installation, access the MCM menu:
1. Open Skyrim and access the MCM through SkyUI
2. Navigate to "iActions [Drunk+] for SkyrimNet"
   - **Note**: The MCM menu may take a few/several/many seconds to appear on first startup
   - **If the menu doesn't appear**: Open console (`~` key) and run:
     ```
     setstage SKI_ConfigManagerInstance 1
     ```
     Then close console, wait a few seconds, and reopen MCM menu
3. Review settings in both "Drunk Behavior" and "Configuration" pages
4. Adjust settings to your preference (all changes apply immediately)

### New Settings in v0.5.0

The following settings are new in v0.5.0:

#### Configuration Page

- **Enable Drink Animations** (default: ON)
  - Toggle drinking/sobering animations
  - **Disable if you prefer no animations** (can still be janky/unreliable)
  - User preference setting

- **Enable Performance Logging** (default: OFF)
  - Logs execution time for key functions to Papyrus logs
  - Use for performance optimization and debugging only
  - Not recommended for normal gameplay

#### Drunk Behavior Page

- **Max Simultaneous Drunk NPCs** (default: 32)
  - Range: 8-128
  - Performance safety measure to prevent too many drunk NPCs at once
  - Adjust based on your system performance

---

## Safe Uninstallation

⚠️ **IMPORTANT**: This mod uses StorageUtil to track drunk NPCs across your save. Always run cleanup before disabling the mod, or NPCs may remain permanently stuck in drunk animations.

**Both methods below provide complete cleanup.** Choose whichever is more convenient for you.

---

### Method 1: MCM (Recommended)

**Why recommended:** Most convenient for typical gameplay situations.

1. Open MCM menu in-game
2. Navigate to "iActions [Drunk+] for SkyrimNet" → "Configuration" page
3. Click "Prepare for Uninstall" → Confirm with "Yes"
4. Wait for confirmation: "Uninstall complete. Save your game, exit Skyrim completely, then disable the mod ESL in MO2."
5. **Save your game**
6. **Exit Skyrim completely** (to desktop)
7. Disable `iActions.esp` in your mod manager

---

### Method 2: WebUI (Alternative)

**When to use:**
- If MCM is broken or inaccessible
- When upgrading from 0.3.0/0.4.0 and MCM pages appear blank
- If you prefer the WebUI for debugging

**⚠️ CRITICAL:** Use the `WebUI_PrepareForUninstall()` function. This provides the same complete cleanup as MCM.

**WebUI Access Steps:**
1. Open SkyrimNet's WebUI **Game Data Explorer** interface
2. Click the **📜 Quests** button
3. Find **"iActions MCM"** and click the **🔍 View Scripts** button
4. Click the **"iActions_MCM"** entry to expand it
5. Find **"WebUI_PrepareForUninstall"** and click the green **"Execute Function"** button
6. Refocus Skyrim and wait for notification: **"[iAct] Uninstall complete. Save your game, exit Skyrim, then disable the mod."**
7. **Save your game**
8. **Exit Skyrim completely** (to desktop)
9. Disable `iActions.esp` in your mod manager

**DO NOT use the old WebUI method** (calling `PrepareForUninstall()` directly on DrunkSystem script). That method is incomplete and deprecated.

---

### What Gets Cleaned Up (Both Methods)

- ✅ All drunk NPCs sobered
- ✅ All inventory transfer snapshots cleared (JDB storage)
- ✅ All StorageUtil tracking data removed
- ✅ All alcohol cache data cleared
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
- ✅ All JDB storage cleared
- ✅ All alcohol cache cleared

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

This is not unique to iActions:

- **Every script-based mod** leaves these references after uninstall
- Skyrim Special Edition, Fallout 4, and other Creation Engine games all work this way
- It's a fundamental limitation of Bethesda's save file format
- No mod author can prevent this - it's engine-level behavior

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
Access via MCM → "iActions [Drunk+] for SkyrimNet" → "Configuration" page:
- **List All Drunk NPCs** - Shows all currently drunk NPCs with their levels (now uses 5-tier system)
- **Clear All Drunk NPCs** - Emergency cleanup, removes ALL drunk NPCs immediately (requires confirmation)
- **Scan & Fix Orphaned Drunks** - Finds and fixes NPCs stuck in drunk faction

### WebUI Access (Alternative Method)
You can also use the WebUI to call these functions for debugging:
- **ListDrunkMembersNotify** - Shows all currently drunk NPCs with their levels
- **ClearAllDrunkMembersNotify** - Emergency cleanup, removes ALL drunk NPCs immediately
- **ScanAndFixOrphanedDrunksNotify** - Finds and fixes NPCs stuck in drunk faction
- **RefreshAlcoholCache** - Manually refreshes the alcohol cache system

### Force Push Keybind (In-Game Testing)
Access via MCM → "iActions [Drunk+] for SkyrimNet" → "Configuration" page → "Keybindings":
- **Force Push Key** - Unbound by default
  - **Primary Function**: Pushes objects/NPCs under your crosshair when pressed
  - **Debug Function**: When "Enable Debug Notifications" is ON, also shows drunk levels of NPCs you target
  - Useful for quickly testing drunk NPC interactions or checking NPC drunk status in real-time
  - **Dev note**: The mod author uses Middle Mouse Button (MMB) for this, but bind it to whatever works for you

---

## v0.5.0 Migration Notes

### Critical Changes

**ESL Conversion:**
- Mod converted from ESP to ESL format
- **Requires clean uninstall** - cannot upgrade directly
- FormIDs have changed (OAR Drunk Spell ID now uses ESL format)

**Mod Name Change:**
- **Old**: "SkyrimNet iActions [Drunk+]"
- **New**: "iActions [Drunk+] for SkyrimNet"
- Clarifies that this mod is **not officially developed by the SkyrimNet team**

**5-Tier Drunk System:**
- **Old System** (4 tiers): Tipsy(0), Drunk(1), Plastered(2), Blackout(3)
- **New System** (5 tiers): Buzzed(0), Tipsy(1), Drunk(2), Plastered(3), Blackout(4)
- Drunk spell now applies at Tipsy level and above (level > 0) instead of Drunk and above

**SkyrimNet Integration:**
- Prompt file renamed: `1020_iaction_drunk.prompt` → `0405_iaction_drunk.prompt`
- **Impact**: Drunk status now injected much earlier in AI processing pipeline
- Results in more consistent drunk behavior in NPC dialogue

### New Dependencies

**Required (NEW in v0.5.0):**
- **JContainers SE** - Required for optimized alcohol cache and JDB storage
- **powerofthree's Papyrus Extender** - Required for inventory optimization

### Performance Improvements

- **Inventory Cleanup**: 544ms → ~1ms (99% improvement via JDB storage)
- **Alcohol Detection**: O(n) → O(1) via hash map cache
- **Potion Scanning**: Multiple calls → Single PO3 native call
- **Cache System**: One-time cost of 10-50ms for FormList setup

### MCM Menu Changes
- **v0.4.0**: Drunk Behavior, Configuration
- **v0.5.0**: Same pages, updated with new settings and 5-tier drunk system info

### Default Setting Changes
- **Auto-Take Alcohol**: Still defaults to **OFF**
- **Cooldowns**: Remain at 20 seconds for all major actions
- **New Defaults**: Max Drunk Members (32), Enable Animations (ON), Performance Logging (OFF)

---

## Performance Considerations

### Animation Settings
If you experience lag or freezing when NPCs drink:
1. Open MCM → "Configuration" page
2. Toggle **"Enable Drink Animations"** to OFF
3. NPCs will still get drunk, but without the 3-second animation delays

### Performance Logging
Enable this only for debugging:
1. Open MCM → "Configuration" page
2. Toggle **"Enable Performance Logging"** to ON
3. Check Papyrus logs for execution timing information
4. **Disable when not debugging** - adds overhead to track timing

### Max Drunk NPCs
Adjust based on system performance:
- **Lower-end systems**: Set to 8-16
- **Mid-range systems**: Keep at default 32
- **High-end systems**: Can increase up to 128

---

For additional troubleshooting and detailed feature documentation, see the [User Guide](02_userdoc.md) and [Reference](05_reference.md) pages.
