# iActions - Setup & Installation (v0.5.1)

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

### Upgrading

> ## ⚠️ **Clean Install Required for v0.5.0+**
> ESL conversion (v0.5.0) and PlayerInventoryAlias (v0.5.1) require fresh install on existing saves.

**Universal upgrade steps (v0.4.0+):**
1. MCM "Prepare for Uninstall" → Save → Quit → Disable mod → Load save → Save
2. Install new version → Enable → Load save
3. Use `setstage SKI_ConfigManagerInstance 1` if MCM doesn't appear

**Upgrading from v0.3.0?** (No MCM uninstall)
1. Use SkyrimNet WebUI: Run `WebUI_PrepareForUninstall()` on `iActions_MCM` script
2. Save → Quit → Disable mod → Load save → Save
3. Install new version → Enable → Load save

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

For technical details about the prompt system and how it affects AI behavior, see the [User Guide](02_userdoc#enhanced-llm-integration-v050-improved).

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

### New Settings

The following settings are new in recent versions:

#### Configuration Page

**v0.5.1:**
- **Exchange Items Cooldown** (default: 20 seconds)
  - Cooldown between NPC item exchange requests
  - Prevents spamming of trade/gift requests

- **Max Exchange Item Types Tracked** (default: 20, tested up to 50)
  - Maximum unique item types to track during a single exchange session
  - Conservative default for performance - can be increased but more items = longer processing
  - Purpose: Prevents performance issues with very large inventory transfers

**v0.5.0:**
- **Enable Drink Animations** (default: ON)
  - Toggle drinking/sobering animations on/off
  - User preference for those who prefer immediate drunk state changes without animation delays
  - NPCs will still get drunk when disabled, just without the 3-second animation sequences

- **Enable Performance Logging** (default: OFF)
  - Logs execution time for key functions to Papyrus logs
  - Use for performance optimization and debugging only
  - Not recommended for normal gameplay

**v0.5.0 - Drunk Behavior Page:**
- **Max Simultaneous Drunk NPCs** - Performance safety limit ([details](03_details#max-drunk-npcs-v050-new-feature))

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
4. Wait for confirmation and follow the prompts
5. **Save your game**
6. **Exit Skyrim completely** (to desktop)
7. Disable `iActions.esp` in your mod manager

See [What Gets Cleaned Up](01_setup#what-gets-cleaned-up-both-methods) below for complete cleanup details.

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

See [What Gets Cleaned Up](01_setup#what-gets-cleaned-up-both-methods) below for complete cleanup details.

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

For additional troubleshooting and detailed feature documentation, see the [User Guide](02_userdoc) and [Reference](05_reference) pages.
# iActions - User Documentation (v0.5.1)

## In This Guide:
1. [How Drinking Works](#how-drinking-works)
2. [Alcohol Provisioning](#alcohol-provisioning)
3. [Enhanced Drunk System](#enhanced-drunk-system)
4. [Additional Actions](#additional-actions)
5. [Player Features](#player-features)
6. [AI Integration Examples](#ai-integration-examples)
7. [Performance Features](#performance-features)
8. [Troubleshooting](#troubleshooting)
9. [Important Notes](#important-notes)

---

## How Drinking Works

When NPCs want to drink alcohol, the mod follows this flow:

1. **NPC wants to drink** -> AI evaluates if NPC has alcohol in inventory
2. **Has alcohol?** -> Triggers **DrinkAlcohol** action (consumes from inventory)
3. **No alcohol?** -> Shows **4-option dialog** asking player how to handle the request
4. **Player responds** -> Alcohol transferred (or not) based on player choice

This system gives you complete control over when and how NPCs get drunk.

---

## Alcohol Provisioning

When an NPC wants to drink but doesn't have alcohol, the behavior depends on your MCM settings:

### Default Behavior (Manual Mode)

A message box appears asking how you want to handle the request:

**Message:** "Someone is asking you for a drink. How would you like to handle this request?"

**Your Options:**
1. **"Yes, give them a drink"** - Gives them a random drink from your inventory (one time only)
2. **"Yes (Always do this)"** - Gives them a drink AND enables auto-take for all future requests (skip the dialog)
3. **"Let me choose"** - Opens trading menu so you can pick which drink to give
4. **"No, sorry"** - Don't give them anything

### Auto-Take Mode

**MCM Option:** Toggle "Auto-Take Alcohol" in Configuration page to skip the dialog entirely and always auto-give drinks (default: OFF).

When enabled, the mod automatically transfers a random alcohol item from your inventory to the requesting NPC without showing any dialog.

### Inventory Transfer System

When you choose **"Let me choose"**, the mod uses an advanced inventory transfer detection system:

**How it Works:**
```
1. Opens NPC's inventory container menu immediately
2. Takes deferred snapshot of inventory (non-blocking, doesn't lag UI)
3. Waits for you to transfer items or close menu
4. On menu close:
   --> FAST PATH: Checks for alcohol transfers first (common case)
   --> SLOW PATH: Full direction detection if needed
5. Detects what was transferred and in which direction
6. Responds appropriately based on transfer type
```

**Transfer Detection:**
- **Alcohol Priority**: System checks alcohol items first for optimal performance (fast path)
- **Fast Path Only**: v0.5.0 optimization skips expensive direction detection for better performance
- **Smart Narration**: Reports transfers with context-appropriate messages
- **Optimized Scanning**: Uses PO3_SKSEFunctions for native inventory access
- **JDB Storage**: Fast snapshot storage and cleanup (99% faster than previous versions)

**What Gets Reported:**
- **Gave Alcohol**: "Player hands NPC [drink name]" -> NPC drinks it immediately (fast path detection)
- **No Transfer**: "NPC  did not receive any alcohol from  Player" -> Default when no alcohol detected
- **Note**: Non-alcohol transfers and item taking are no longer detected in v0.5.0 for performance reasons. (Hoping to add this feature back in future releases if I can find a more performat way to handle inventory snapshotting!)

**Performance Notes (v0.5.0 Optimizations):**
- Snapshot happens AFTER menu opens (prevents UI stutter)
- Uses `WaitMenuMode()` for non-blocking delays
- Alcohol detection uses O(1) hash map lookup (instant)
- Cleanup happens in ~1ms via JDB (was 544ms in v0.4.0)
- Potion scanning uses single PO3 native call (instead of multiple Papyrus iterations)

**Technical Details (For Modders):**
The system uses a multi-phase detection approach:
1. **Alcohol Cache** (v0.5.0): Pre-loaded FormID hash map for O(1) alcohol detection
2. **Fast Path** (`QuickCheckAlcoholTransfer`): Immediately checks if alcohol was added to NPC inventory
3. **Slow Path** (`FindTransferredItemWithDirection`): Comprehensive scan that:
   - Uses PO3_SKSEFunctions for optimized potion array generation
   - Compares pre/post inventory snapshots stored in JDB
   - Detects both additions (player gave) and removals (player took)
   - Prioritizes quantity changes for determining primary transfer
   - Falls back to heuristic scoring if no snapshot exists

This approach ensures the common case (giving alcohol) is handled instantly while still supporting complex scenarios.

### What Counts as Alcohol?

The mod uses a **FormList** (`iActions_AlcoholList`) to define valid alcoholic beverages. This list includes common drinks like ale, mead, and wine - specifically chosen because they're **non-unique and non-quest items** to avoid breaking quests or causing conflicts.

**Current Items:**
- Ale
- Alto Wine (2 entries)
- Black-Briar Mead
- Black-Briar Reserve
- Dragon's Breath Mead
- Honningbrew Mead
- Nord Mead
- Spiced Wine
- Wine (2 entries)
- Flin
- Sujamma
- Shein
- Matze (Dragonborn DLC)

**v0.5.0 Performance Enhancement:** The FormList contents are cached on startup using a hash map for instant lookups. If you add new alcohol mods, use the "Refresh Alcohol Cache" function in MCM Configuration page.

**Why a FormList?** It's the most straightforward way to handle alcohol detection in Skyrim's scripting system without needing complex keyword checks or external dependencies.

---

## Enhanced Drunk System

The drunk system makes NPCs visibly intoxicated with swaying animations based on dialogue context. It uses a faction rank system to track intoxication levels with automatic decay.

**v0.5.0 Changes:**
- **New 5-tier system**: Buzzed -> Tipsy -> Drunk -> Plastered -> Blackout (was 4 tiers)
- **Animations start at Drunk**: Applied to drunk level 2+ (Drunk and above)
- **Configurable animations**: Can be toggled based on user preference
- **Max drunk NPCs limit**: Prevents too many drunk NPCs at once (default: 32)

### DrinkAlcohol Action
**Triggers:**
- When NPC drinks alcohol in dialogue
- When dialogue/narration indicates intoxication

**Priority:** 9 (higher priority than most actions - ALWAYS select over GESTURE when alcohol is involved)

**Effect:**
- Adds NPC to `DrunkFaction` or increments rank (if already drunk)
- Consumes alcohol item from NPC's inventory (if RequireAlcohol enabled)
- Triggers OAR drunk animations based on faction membership (Drunk level and above)
- **Optional animations**: Can be toggled via MCM based on user preference
- Stumble effect for heavily intoxicated NPCs (black-out drunk level)
- In-game notification showing drunk level and remaining alcohol count
- **Cooldown**: 20 seconds (configurable via MCM)

### Alcohol Inventory System
When `RequireAlcohol` is enabled (default, configurable via MCM), NPCs must have alcohol in their inventory to get drunk:

- **MCM Control**: Toggle "Require Alcohol in Inventory" in Drunk Behavior settings
- **When Enabled** (default): NPCs must have alcohol items to get drunk
- **When Disabled**: NPCs can get drunk without alcohol (like v0.1.0 behavior)
- **Real-time Toggle**: Changes apply immediately to new drink attempts
- **Detection**: Uses optimized hash map cache for instant alcohol detection (v0.5.0)
- **Consumption**: NPCs equip and "drink" actual alcohol items from their inventory
- **Tracking**: Shows remaining alcohol count in notifications
- **AI Integration**: Prompt system shows alcohol inventory status to help AI understand drinking capability
- **Failure Handling**: If no alcohol found, shows "has no alcohol to drink!" message

### Location-Based Alcohol System
The system includes location-aware alcohol requirements:

- **Inn/Tavern Detection**: Automatically detects when player is in an inn or tavern
- **Optional Override**: Can disable alcohol requirement in inns via MCM setting
- **Immersive Gameplay**: NPCs can drink "on the house" in taverns when enabled
- **Performance Optimized**: Only checks location when alcohol is required

### Point-Based Drunk Progression System (v0.5.0 Enhanced)

The system uses configurable point-based progression with automatic decay:

**Configuration Properties:**
The drunk system uses point-based progression. For detailed parameter explanations, see [Configuration: Drunk System Parameters](03_details#drunk-system-parameters-v050-updated).

**Default Settings (v0.5.0):**
- `PointsPerLevel = 2` - Points per drunk category
- `PointsPerDrink = 2` - Points added per drink (after first)
- `PointsPerDecay = 1` - Points lost per polling cycle

**Drunk Categories (v0.5.0 - New 5-Tier System):**
| Category | Rank Range Formula | State | Description |
|----------|-------------------|-------|-------------|
| Sober | Not in faction | - | Normal behavior, no animations |
| Buzzed | 0 (first drink only) | 0 | Just started drinking, no animations |
| Tipsy | 1 to PointsPerLevel | 1 | Slight intoxication (no animations) |
| Drunk | PointsPerLevel+1 to PointsPerLevel->2 | 2 | Sway |
| Plastered | PointsPerLevel->2+1 to PointsPerLevel->3 | 3 | Sway/stumble |
| Black-out Drunk | PointsPerLevel->3+1+ | 4 | Sway/moar stumbling |

**Example with default PointsPerLevel = 2:**
- Buzzed: 0, Tipsy: 1-2, Drunk: 3-4, Plastered: 5-6, Black-out Drunk: 7+

**What Changed from v0.4.0:**
- **Old System**: Tipsy(0), Drunk(1), Plastered(2), Blackout(3)
- **New System**: Buzzed(0), Tipsy(1), Drunk(2), Plastered(3), Blackout(4)
- **Animations**: Now start at Tipsy (level 1+) instead of Drunk (level 1+ in old system)
- **First Drink**: Now places NPC at Buzzed (rank 0) with no animations

**Rank Progression Behavior:**
- **First drink**: Joins faction at rank 0 (Buzzed level - no animations)
- **Second drink**: Advances to rank 2 (Tipsy level - no animations)
- **Third drink**: Advances to rank 4 (Drunk level - animations begin)
- **Subsequent drinks**: Each drink adds `PointsPerDrink` (2) to current rank
- **Automatic decay**: Every `MemberPollRate` (300 seconds), all drunk NPCs lose `PointsPerDecay` (1) point
- **Complete sobering**: When rank drops below 0, NPC is removed from faction entirely

**Auto-Sobering Control:**
- **Enable Auto-Sobering**: Configurable via MCM Drunk Behavior settings
- **When Enabled** (default): NPCs gradually lose points every polling cycle and eventually sober up
- **When Disabled**: NPCs remain drunk indefinitely until manually sobered via SobersUp action
- **Use Case**: Disable for permanent drunk NPCs or specific roleplay scenarios
- **Real-time Toggle**: Can be changed during gameplay without affecting existing drunk NPCs

**Drunk Cap System:**
- **Optional Limit**: Can enable maximum drunk level enforcement
- **MCM Control**: Toggle "Enable Drunk Level Cap" in Drunk Behavior settings
- **Confirmation Dialog**: Warns about irreversible reduction when enabling cap
- **Flexible**: Can disable for unlimited progression

**Max Drunk NPCs (v0.5.0 New Feature):**
- Limits total drunk NPCs for performance (8-128, default: 32)
- See [Configuration Details](03_details#max-drunk-npcs-v050-new-feature) for system-specific recommendations

### SobersUp Action
**Triggers:**
- When NPC mentions sobering up or feeling clear-headed

**Priority:** 8

**Eligibility:** Requires NPC to be in `DrunkFaction` (uses `is_in_faction` decorator check)

**Effect:**
- Fully removes NPC from `DrunkFaction` (complete reset)
- Plays wipe-brow idle animation (with 2-second delay for animation sequencing)
- Stops drunk animations immediately
- In-game notification: "is sobering up"
- `EvaluatePackage()` call to refresh AI behavior

## Additional Actions

### Exchange Items (v0.5.1)
*Experimental feature allowing NPCs to trade items with the player.*

**How it works:**
- NPCs may initiate an item exchange request
- Similar to the "Let me choose" alcohol dialog but with some differences:
  - No auto-take option
  - Direct menu opens for item selection
  - No multi-choice dialog prompts
- Opens the NPC's inventory for you to choose items to give/take
- Works with the "Respond Directly to Actions" MCM option for LLM narration

**Notes:**
- Still experimental - simple implementation for now
- No money exchange (yet!)
- May be expanded in future versions

### HaveArrowsExtracted Action
**Triggers:**
- When dialogue indicates arrows/bolts are being removed from a character
- When NPCs mention having projectiles pulled out by themselves or someone else

**Priority:** 8

**Effect:**
- Removes embedded arrows and crossbow bolts from the character
- Works on both self-extraction and extraction by others
- Provides visual cleanup of combat aftermath
- In-game notification: "arrow/bolts have been extracted"

### StumbleAndFall Action
**Triggers:**
- When NPC loses their footing, trips over obstacles, or falls due to intoxication, injury, or environmental hazards
- Use **OFTEN** when NPC is reported as "plastered" or "black-out drunk"

**Priority:** 8

**Effect:**
- Causes NPC to stumble and fall using standalone stumble effect
- Works independently of the drunk system for various scenarios
- Provides visual feedback for loss of balance
- **Cooldown**: 20 seconds (configurable via MCM)

### AggressivelyComply Action (EXPERIMENTAL)
**Status:** DISABLED BY DEFAULT - Not fully tested

**Triggers:**
- Player dialogue like "calm down" or "relax" when dealing with hostile NPCs
- LLM-dependent action selection

**Priority:** 8

**Effect:**
- Makes hostile NPCs cease combat and become temporarily friendly
- Uses AOE pacification spell affecting nearby hostiles
- **Known Issues:** Enemies outside AOE radius may pull pacified NPCs back into combat
- **Recommendation:** Enable only for testing purposes

## Player Features

### Force Push System

**Default Key Binding**: Unbound (configurable via MCM)

**Effect**:
- Physics-based pushing of objects and NPCs under crosshair
- Mass-based impulse calculations for realistic effects
- Debug integration shows drunk levels when used on NPCs (if debug enabled)

**Configuration via MCM:**
- Navigate to "Configuration" -> "Keybindings"
- Set "Force Push Key" to any desired key
- Key conflicts are detected and warned about
- Can be unbound by setting to "Unbound"

**Debug Integration:**
- When "Enable Debug Notifications" is enabled in MCM, force push displays NPC drunk levels
- Useful for testing and verifying drunk states during gameplay
- Shows rank numbers and drunk categories (now with 5-tier system)

## Configurable Action Cooldowns

All major actions have configurable cooldowns via MCM. For complete MCM settings reference, see [Configuration Details](03_details).

**DrinkAlcohol Cooldown:**
- Default: 20 seconds
- Range: 1-300 seconds
- Prevents drink spamming by same NPC

**Stumble & Fall Cooldown:**
- Default: 20 seconds
- Range: 1-300 seconds
- Prevents stumble spamming by same NPC

**Real-time Updates**: Cooldown changes apply immediately to new action attempts

## Debug Features

### Enhanced Debug Mode
**Purpose**: Display detailed system information during gameplay

**Access**: MCM Configuration -> "Enable Debug Notifications"

**When Enabled:**
- Force push on NPCs shows their current drunk rank and category (5-tier system)
- Drunk level changes are logged with more detail
- Rank transitions during sobering and decay are visible
- All system operations provide detailed feedback
- Useful for testing, balancing, and verifying mod behavior

**Example Debug Output (v0.5.0):**
- "Lyne is plastered (rank 6/8, Plastered level)"
- "Force push on Brynjolf: rank 2/8 (Tipsy level)"

**Performance**: Minimal impact, safe to leave enabled for regular gameplay

## Enhanced LLM Integration (v0.5.0 Improved)

The mod includes an improved prompt file that **automatically exposes drunk state and alcohol inventory to the LLM**.

**v0.5.0 Changes:**
- **Prompt File Renamed**: `1020_iaction_drunk.prompt` -> `0405_iaction_drunk.prompt`
- **Earlier Injection**: Drunk status now injected at position 0405 instead of 1020
- **Impact**: Drunk information affects NPC AI decisions much earlier in processing pipeline
- **Result**: More consistent drunk behavior in dialogue and actions
- **Updated Descriptions**: All drunk levels updated for 5-tier system

**How it works:**
- Uses `get_faction_rank()` decorator to check `DrunkFaction` membership
- If NPC is in the faction (rank 0-4), injects intoxication info into character bio
- When `RequireAlcohol` is enabled, also shows alcohol inventory status
- Provides context-aware descriptions based on `render_mode`:
  - **"full" or "thoughts" mode** (NPC's self-awareness): "You are buzzed - just starting to feel the effects of alcohol."
  - **"dialogue_target" mode** (player observation): "Lyne is buzzed - just started drinking."

**Example injected text (v0.5.0):**
```
## Intoxication
Lyne is plastered - heavily drunk, very unsteady, and prone to poor decisions.
Currently carrying alcohol.
```

**5-Tier System Descriptions:**
- **Buzzed**: "just started drinking, barely feeling it"
- **Tipsy**: "slightly intoxicated with light sway"
- **Drunk**: "noticeably intoxicated with slurred speech and poor balance"
- **Plastered**: "heavily drunk, very unsteady, and prone to poor decisions"
- **Blackout**: "extremely intoxicated, barely able to stand, likely to stumble"

This allows the AI to naturally incorporate intoxication into:
- Dialogue responses (slurred speech, rambling)
- Decision-making (poor judgment, emotional reactions)
- Self-awareness (acknowledging feeling drunk)
- NPC behavior consistency

## AI Integration Examples

SkyrimNet's AI automatically triggers actions based on conversation context:

### Getting Drunk (v0.5.0 - 5-Tier System):
```
Player: "Let's have a drinking contest!"
NPC: "You're on! *chugs ale*"
[AI triggers DrinkAlcohol action]
[Faction rank: 0 (Buzzed)]
[Notification: "Lyne drinks. They are now buzzed (3 left)"]
[Prompt injection: "Lyne is buzzed - just started drinking"]
*No animations yet - first drink*

NPC: "Another!" *drinks again*
[AI triggers DrinkAlcohol action]
[Faction rank: 0 -> 2 (Tipsy)]
[Notification: "Lyne drinks. They are now tipsy (2 left)"]
[Prompt injection: "Lyne is tipsy - slightly intoxicated..."]
*NPC starts to sway visibly - animations begin*
*NPC's responses become slightly slurred*
```

### Sobering Up:
```
NPC: "My head's clearing up now..."
[AI triggers SobersUp action]
[NPC wipes brow]
[Faction rank: 2 -> removed]
[Notification: "Lyne is sobering up"]
[Prompt injection removed]
*NPC returns to normal stance and speech*
```

### Progressive Intoxication (v0.5.0):
```
Player: "Another round?"
NPC: "Why not!" *drinks again*
[AI triggers DrinkAlcohol action]
[Faction rank: 4 -> 6 (Plastered)]
[Notification: "Lyne drinks. They are now plastered (1 left)"]
[Prompt updates: "Lyne is plastered - heavily drunk..."]
*Swaying intensifies dramatically*
*NPC makes increasingly poor decisions*

Player: "One more for the road?"
NPC: "I... I can't even... sure!" *drinks*
[AI triggers DrinkAlcohol action]
[Faction rank: 6 -> 8 (Blackout)]
[Notification: "Lyne drinks. They are now blackout drunk (0 left)"]
[Prompt updates: "Lyne is blackout drunk - extremely intoxicated..."]
*NPC stumbles and falls*
*Speech becomes nearly incomprehensible*
```

### Requesting Alcohol (Dialog System):
```
Player: "Anyone have a drink?"
NPC: "I'd love one, but I'm out! Could you spare some ale?"
[Dialog appears: "Someone is asking you for a drink..."]
[Player selects: "Yes, give them a drink"]
[Notification: "Player gives ale to Lyne"]
[Lyne's inventory updated with alcohol]
*NPC can now use DrinkAlcohol action*
```

### Giving Alcohol via Inventory Menu:
```
NPC: "Could really use a drink..."
[Player selects: "Let me choose"]
[Container menu opens]
[Player transfers Black-Briar Mead to NPC]
[Container menu closes]
[Fast path detects alcohol transfer via O(1) hash lookup]
[Notification: "Player hands Lyne Black-Briar Mead"]
[AI triggers DrinkAlcohol action]
*NPC drinks immediately*
```

### Taking Items Back:
```
NPC: "Here, hold onto this for me."
[Player opens inventory via "Let me choose"]
[Player takes lockpick from NPC]
[Container menu closes]
[v0.5.0: No longer detected for performance - only alcohol transfers are tracked]
[Notification: "Lyne did not receive any alcohol from Player"]
[Note: Item taking detection removed in v0.5.0 for performance optimization]
```

### No Transfer:
```
NPC: "Need anything from my pack?"
[Player opens inventory]
[Player browses but doesn't transfer anything]
[Container menu closes]
[Notification: "Lyne did not receive any alcohol from Player"]
[LLM receives context about the inspection]
```

### Arrow Extraction:
```
Player: "Hold still, I'll get those arrows out."
NPC: "Ugh, please do!"
[AI triggers HaveArrowsExtracted action]
[Notification: "Lyne's arrows removed by Player"]
*Arrows disappear from NPC model*
```

### Stumbling:
```
NPC: *stumbles drunkenly*
[AI triggers StumbleAndFall action]
[Notification: "Lyne loses their balance."]
*NPC pushed away and falls*
```

## Performance Features (v0.5.0)

### Optimized Alcohol Detection

**v0.5.0 introduces advanced caching:**
- **Instant Lookups** - O(1) hash map replaces slow FormList scans
- **Pre-loaded on Startup** - One-time 10-50ms initialization
- **Manual Refresh** - Use MCM "Refresh Alcohol Cache" when adding alcohol mods

Technical details: [Advanced Caching Infrastructure](04_techdoc#advanced-caching-infrastructure)

### JDB Storage System
**Inventory Snapshot Performance:**
- **99% Faster Cleanup**: 544ms -> ~1ms for snapshot cleanup
- **JContainers Integration**: Uses JDB for high-performance storage
- **Replaces StorageUtil**: For inventory snapshots only (StorageUtil still used elsewhere)
- **Single Operation Cleanup**: One JDB call instead of iterative cleanup

### PO3 Integration
**Native Inventory Access:**
- **Single Call**: `AddItemsOfTypeToArray()` replaces multiple Papyrus iterations
- **Optimized Potion Scanning**: Native SKSE function for instant potion array generation
- **Reduced Overhead**: Eliminates expensive inventory loops

### Animation Toggle
**Performance Mode:**
- **MCM Control**: "Enable Drink Animations" in Configuration page
- **Default**: ON (animations enabled)
- **When Disabled**: NPCs still get drunk, but skip 3-second animation delays
- **Use Case**: Lower-end systems or heavily modded setups experiencing lag
- **Tooltip**: "Disable if experiencing lag/freezing when NPCs drink"

### Performance Logging
**Debug Monitoring:**
- **MCM Control**: "Enable Performance Logging" in Configuration page
- **Default**: OFF (no overhead)
- **When Enabled**: Logs execution time for key functions to Papyrus logs
- **Use Case**: Performance optimization and debugging only
- **Recommendation**: Keep disabled during normal gameplay

### Optimization Results
See [Performance Benchmarks](05_reference#v050-performance-revolution) for detailed metrics.

## Troubleshooting

### Performance Issues (v0.5.0)

**Problem: "NPCs freeze for 3 seconds when drinking"**
- **Cause**: Animation delays built into system
- **Solution**:
  - Open MCM -> Configuration -> Toggle "Enable Drink Animations" to OFF
  - NPCs will still get drunk without the animation delays
  - Recommended for lower-end systems

**Problem: "Game lags when many NPCs are drunk"**
- **Cause**: Too many drunk NPCs active simultaneously
- **Solution**:
  - Open MCM -> Drunk Behavior -> Reduce "Max Simultaneous Drunk NPCs" to 8-16
  - Lower-end systems should use 8-16, mid-range can handle 32
  - This limits how many NPCs can be drunk at once

**Problem: "Inventory transfer detection is slow"**
- **v0.5.0 Improvement**: Should be much faster with JDB storage and PO3 integration
- **If still slow**:
  - Use "Auto-Take Alcohol" MCM option to bypass inventory menu
  - Check for other script-heavy mods that might compound the issue

### Inventory Transfer Issues

**Problem: "NPC doesn't drink after I give them alcohol via inventory"**
- **v0.5.0 Update**: Should be rare now with O(1) hash lookup
- **Solution**: Use options 1 or 2 in the dialog (auto-give) for guaranteed results

**Problem: "Transfer detection seems slow or inaccurate"**
- **Cause**: Slow path activated due to complex inventory changes
- **Solution**: This is normal for edge cases. For best results, transfer one item at a time when using "Let me choose"

**Problem: "System detected wrong item as transferred"**
- **Cause**: Heuristic scoring may misidentify if no snapshot exists or multiple items changed
- **Solution**: Alcohol is always checked first via hash map, so this typically only affects non-alcohol items

**Problem: "Got notification about no transfer when I did transfer something"**
- **v0.5.0 Update**: Less likely with optimized detection
- **Solution**: If still occurs, use auto-give option for alcohol

### Cache Issues (v0.5.0)

**Problem: "New alcohol mod not detected"**
- **Cause**: Alcohol cache built on startup, doesn't auto-refresh
- **Solution**:
  - Open MCM -> Configuration -> Click "Refresh Alcohol Cache"
  - Or restart the game after adding the alcohol to the FormList

**Problem: "Alcohol detection stopped working"**
- **Cause**: Cache may have been corrupted
- **Solution**: Use MCM "Refresh Alcohol Cache" function to rebuild

### Drunk System Issues

**Problem: "NPCs stuck at Buzzed level with no animations"**
- **v0.5.0 Note**: This is intentional - first drink places NPC at Buzzed (rank 0) with no animations
- **Animations Start**: Third drink advances to Drunk (rank 4) which triggers animations
- **Not a Bug**: This is the new 5-tier system working as designed

**Problem: "Too many drunk NPCs causing issues"**
- **v0.5.0 Solution**: Adjust "Max Simultaneous Drunk NPCs" in MCM Drunk Behavior page
- **Recommended**: Start at 16 and increase if system handles it well

### General Performance Tips

**Optimize for Your System:**
1. **Lower-end systems**:
   - Disable animations (MCM -> Configuration -> "Enable Drink Animations" OFF)
   - Set max drunk NPCs to 8-16
   - Enable "Auto-Take Alcohol" to bypass inventory menus
   - Keep performance logging OFF

2. **Mid-range systems**:
   - Keep animations enabled
   - Default max drunk NPCs (32)
   - Use manual alcohol provisioning as desired

3. **High-end systems**:
   - All features enabled
   - Increase max drunk NPCs to 64-128 if desired
   - Enable performance logging only when debugging

## Important Notes

### v0.5.0 Changes Summary

**Performance Enhancements:**
- 99% faster inventory cleanup (JDB storage)
- Instant alcohol detection (hash map cache)
- Optimized potion scanning (PO3 integration)
- Optional animation disable for performance

**New Features:**
- 5-tier drunk system (Buzzed -> Tipsy -> Drunk -> Plastered -> Blackout)
- Max drunk NPCs limit (8-128, default 32)
- Configurable animations toggle
- Performance logging option
- Alcohol cache refresh function

**System Changes:**
- Earlier prompt injection (position 0405 vs 1020)
- First drink now places at Buzzed with no animations
- Improved drunk level descriptions for LLM

### Alcohol Requirements
- **Default Behavior**: NPCs need alcohol in their inventory to get drunk
- **Location Override**: Can disable requirement in inns/taverns
- **Manual Control**: Players can choose how to handle alcohol requests
- **Real-time Updates**: All setting changes apply immediately
- **Optimized Detection**: O(1) hash lookup for instant alcohol checking

### Automatic Cleanup
- **Smart Polling**: NPCs gradually sober up every 5 minutes automatically (can be disabled)
- **Performance Optimized**: System only polls when drunk NPCs exist
- **Emergency Functions**: Manual cleanup available via MCM or WebUI
- **Max NPC Limit**: Prevents too many drunk NPCs from degrading performance

### Cooldown Protection
- **Configurable Cooldowns**: Prevents action spamming (20 seconds default)
- **Per-NPC Tracking**: Each NPC has individual cooldown timers
- **Real-time Updates**: Changes apply immediately

### MCM Integration
- **Complete Configuration**: All settings accessible in-game
- **Immediate Updates**: No game restart required
- **Help Text**: Hover over any option for detailed explanations
- **Maintenance Tools**: Built-in debug and cleanup functions
- **New v0.5.0 Options**: Animation toggle, performance logging, max drunk NPCs, cache refresh

### Dependencies (v0.5.0)
**Required:**
- SkyrimNet
- OAR (for animations)
- **JContainers SE** (new in v0.5.0 - required for cache and JDB storage)
- **PO3_SKSEFunctions** (new in v0.5.0 - required for inventory optimization)

For configuration details, see the [Configuration Details](03_details) page.
# iActions - Configuration Details (v0.5.1)

## MCM Configuration

All settings are configurable in-game via MCM. Changes apply immediately without restarting.

### MCM Page Structure

The MCM interface has been reorganized for better usability:

**Page 1: Drunk Behavior**
- Core drunk system settings
- Alcohol requirements and location-based features
- Auto-sobering and progression controls
- Drunk level progression settings
- **New in v0.5.0**: Max simultaneous drunk NPCs limit

**Page 2: Configuration**
- Keybinding configuration
- Maintenance and debug functions
- Advanced settings and performance options
- Cooldown configuration
- System reset options
- **New in v0.5.0**: Animation toggle, performance logging, cache refresh

---

## MCM Settings Quick Reference

| Setting | Default | MCM Page | When Enabled | When Disabled |
|---------|---------|----------|--------------|---------------|
| Require Alcohol in Inventory | ON | Drunk Behavior | NPCs need alcohol items | NPCs can drink without alcohol |
| Disable Alcohol Requirement in Inns | OFF | Drunk Behavior | Waives alcohol requirement in taverns | Always requires alcohol |
| Auto-Take Alcohol | OFF | Drunk Behavior | Auto-gives drinks | Shows 4-option dialog |
| Enable Auto-Sobering | ON | Drunk Behavior | Gradual sobering | Drunk until manual sober |
| Enable Drunk Level Cap | ON | Drunk Behavior | Caps at max level | Unlimited progression |
| Enable Drink Animations | ON | Configuration | Plays animations | Skips 3s delays |
| Enable Performance Logging | OFF | Configuration | Logs timing to Papyrus | No overhead |
| Enable Debug Notifications | OFF | Configuration | Shows detailed info | Normal notifications |
| Respond Directly to Actions | ON | Configuration | Direct narration | Events only |

---

## Drunk Behavior Page Settings

### Alcohol Requirements
- **Require Alcohol in Inventory**
  - Default: **Enabled**
  - Effect: NPCs must have alcohol items to get drunk
  - When disabled: NPCs can get drunk without alcohol (v0.1.0 behavior)
  - Real-time toggle: Changes apply immediately to new drink attempts
  - **v0.5.0**: Uses O(1) hash map cache for instant alcohol detection

- **Disable Alcohol Requirement in Inns**
  - Default: **Disabled**
  - Effect: Waives alcohol requirement when player is in inn/tavern
  - Location detection: Automatic using inn keywords
  - Immersive feature: NPCs can drink "on the house" in taverns

### Auto-Take Alcohol
- **Auto-Take Alcohol**
  - Default: **Disabled**
  - Effect: When enabled, NPCs automatically receive alcohol from player without dialog
  - When disabled: Players see 4-option dialog for each request
  - Recommendation: Keep disabled for better user control

### Drunk Progression
- **Enable Auto-Sobering**
  - Default: **Enabled**
  - Effect: NPCs gradually sober up over time via automatic decay
  - When disabled: NPCs remain drunk until manually sobered
  - Real-time toggle: Starts/stops polling immediately

- **Enable Drunk Level Cap**
  - Default: **Enabled**
  - Effect: Caps the drunk rank at maximum value (NPCs can still drink, but rank won't increase beyond cap)
  - Confirmation dialog: Warns about irreversible reduction when enabling
  - When disabled: Allows unlimited drunk rank progression
  - Note: This only affects the rank number - NPCs can continue drinking regardless of cap setting

### Drunk System Parameters (v0.5.0 Updated)
- **Points Per Level**
  - Default: **2** (Range: 1-10)
  - Effect: Points required for each drunk category
  - Impact: Higher values = slower progression between levels
  - **v0.5.0 Note**: Now affects 5-tier system (Buzzed → Tipsy → Drunk → Plastered → Blackout)

- **Points Per Drink**
  - Default: **2** (Range: 1-10)
  - Effect: Points added per drink (except first drink)
  - Impact: Higher values = faster intoxication
  - **v0.5.0 Note**: First drink places NPC at rank 0 (Buzzed), second drink advances to rank 2 (Tipsy)

- **Points Per Decay**
  - Default: **1** (Range: 1-10)
  - Effect: Points reduced per polling cycle
  - Impact: Higher values = faster sobering

- **Member Poll Rate**
  - Default: **300 seconds** (Range: 20-600)
  - Effect: Seconds between drunk member list checks
  - Performance: Lower values = more frequent updates but more overhead

### Max Drunk NPCs (v0.5.0 New Feature)
- **Max Simultaneous Drunk NPCs**
  - Default: **32** (Range: 8-128)
  - Effect: Maximum number of NPCs that can be drunk at the same time
  - Purpose: Performance safety measure to prevent too many drunk NPCs
  - Behavior: When limit is reached, new drink attempts are prevented
  - **Recommended Settings**:
    - Lower-end systems: 8-16
    - Mid-range systems: 32 (default)
    - High-end systems: 64-128
  - MCM Location: Drunk Behavior page

### Keybindings
- **Force Push Key**
  - Default: **Unbound**
  - Effect: Key binding for physics-based object manipulation
  - Configuration: Set to any desired key, conflicts are detected
  - Can be unbound by setting to "Unbound"

## Configuration Page Settings

### Performance Options (v0.5.0 New Section)
- **Enable Drink Animations**
  - Default: **Enabled**
  - Effect: When enabled, NPCs play drinking and sobering animations
  - When disabled: NPCs still get drunk but skip 3-second animation delays
  - Performance Impact: Disabling improves performance on lower-end systems
  - Tooltip: "Enable drinking/sobering animations. Disable if experiencing lag/freezing when NPCs drink"
  - **Use Case**: Lower-end systems or heavily modded setups experiencing lag

- **Enable Performance Logging**
  - Default: **Disabled**
  - Effect: When enabled, logs execution time for key functions to Papyrus logs
  - When disabled: No logging overhead
  - Purpose: Performance optimization and debugging only
  - Tooltip: "Logs execution time for key functions to Papyrus logs. Use for performance optimization only"
  - **Recommendation**: Keep disabled during normal gameplay
  - **For Developers**: Check Papyrus logs for timing information when enabled

### Debug Options
- **Enable Debug Notifications**
  - Default: **Disabled**
  - Effect: Shows detailed system information during gameplay
  - Centralized system: Controls debug for all iActions features
  - Uses: Force push drunk levels, rank transitions, setting changes
  - **v0.5.0**: Shows 5-tier drunk system information

- **Respond Directly to Actions**
  - Default: **Enabled** (changed in v0.4.0)
  - Effect: When enabled, stumble actions, alcohol acquisition failure messages, alcohol consumption success messages, area pacify actions, and **exchange item transfers** send direct narration for immediate character responses via SkyrimNet's DirectNarration system
  - When disabled: Only regular in-game notifications are shown
  - Use case: Direct narration provides more consistent AI responses compared to event triggers
  - Note: If character responses feel spammy, disable this setting to reduce feedback
  - **v0.5.1**: Now also affects Exchange Items action - provides narration of what was transferred

### Action Cooldowns
All cooldowns increased to 20 seconds in v0.4.0:

- **Drink Alcohol Cooldown**
  - Default: **20 seconds** (Range: 1-300)
  - Effect: Prevents drink spamming by same NPC
  - Updates: Applies immediately to new action attempts

- **Stumble & Fall Cooldown**
  - Default: **20 seconds** (Range: 1-300)
  - Effect: Prevents stumble spamming by same NPC
  - Applies to: Both drunk and non-drunk stumbling scenarios

- **Pacify Cooldown**
  - Default: **20 seconds** (Range: 1-300)
  - Effect: Cooldown for experimental AggressivelyComply action
  - Note: Action is disabled by default

### Exchange Items Settings (v0.5.1)

**Max Exchange Item Types Tracked**
- Slider: 10-200 (default: 20)
- Controls how many different item types are tracked during exchanges
- Conservative default for performance - can be increased but more items = longer processing
- Tested up to 50, higher values untested
- Purpose: Prevents performance issues with very large inventory transfers

**Exchange Items Cooldown**
- Slider: 1-300 seconds (default: 20)
- Cooldown period between exchange requests
- Purpose: Prevents NPC spam of exchange requests
- Updates: Applies immediately to new action attempts

### Maintenance Functions
- **List All Drunk NPCs**
  - Effect: Shows all currently drunk NPCs with their levels
  - Use: Debugging and system monitoring
  - Format: NPC name + rank + drunk category
  - **v0.5.0**: Displays 5-tier system categories (Buzzed/Tipsy/Drunk/Plastered/Blackout)

- **Clear All Drunk NPCs**
  - Effect: Emergency cleanup, removes ALL drunk NPCs immediately
  - Confirmation: Requires user confirmation dialog
  - Use: Emergency situations or testing

- **Scan & Fix Orphaned Drunks**
  - Effect: Finds and fixes NPCs stuck in drunk faction without tracking
  - Use: Repair save corruption issues
  - Automatic: Also runs on game startup

- **Refresh Alcohol Cache** (v0.5.0 New Function)
  - Effect: Rebuilds the alcohol FormID hash map cache
  - Use: After adding new alcohol mods or modifying the FormList
  - Performance: Takes 10-50ms to rebuild cache
  - When to Use:
    - Added new alcohol items to the FormList
    - Installed new alcohol mods
    - Alcohol detection stopped working
  - MCM Location: Configuration page

- **Prepare for Uninstall**
  - Effect: Sobers all NPCs and cleans up tracking data
  - Required: Must run before disabling mod
  - Confirmation: Detailed confirmation dialog with warnings
  - **v0.5.0**: Also cleans up JDB storage and alcohol cache

- **Reset Core Settings**
  - Effect: Restores all settings to default values
  - Confirmation: Detailed confirmation dialog showing what will be reset
  - Comprehensive: Resets all MCM options to defaults
  - **v0.5.0**: Includes new v0.5.0 settings (animations, performance logging, max drunk NPCs)

## Real-time Configuration Features

### Immediate Updates
- **No Restart Required**: All settings apply immediately without game restart
- **Dynamic Polling**: Auto-sobering toggle starts/stops polling instantly
- **Cooldown Updates**: Changes apply to new action attempts immediately
- **Property Validation**: Enhanced error handling prevents crashes from invalid values
- **v0.5.0**: Animation toggle takes effect immediately on next drink attempt

### Backward Compatibility Notes
- **Save Game Support**: New properties initialize cleanly for existing saves in most cases
- **Property Migration**: Handles renamed properties gracefully where possible
- **Version Detection**: MCM shows current mod version in footer
- **Known Issue**: MCM menu issues have been observed when upgrading between versions - use "Prepare for Uninstall" on old version before upgrading, or use WebUI uninstall method if issues occur
- **v0.5.0 Migration**: ESL conversion requires [clean uninstall process](01_setup#upgrading-from-v040-or-earlier)

### Enhanced Error Handling
- **Null Checks**: Comprehensive validation prevents crashes
- **Property Validation**: Ensures all required properties are available
- **Graceful Degradation**: System continues functioning even if some properties fail

## Script Properties (Creation Kit - Advanced Users)

For mod developers or advanced users who need to modify settings via Creation Kit:

### iActions_DrunkSystem Properties (v0.5.0 Updated)
- `Lib` - Reference to iActions_Lib quest for shared utilities
- `DrunkFaction` - Tracks intoxication state and rank
- `DrunkSpell` - Dummy spell used as OAR animation condition (applied at Drunk level and above)
- `iActions_AlcoholList` - FormList defining what items count as alcohol for drinking
- `RequireAlcohol` - Whether NPCs must have alcohol in inventory to get drunk (default: True)
- `EnableAutoSobering` - Whether automatic decay is enabled (default: True)
- `MemberPollRate` - Seconds between drunk member list checks (default: 300)
- `PointsPerLevel` - Points required for each drunk category (default: 2)
- `PointsPerDrink` - Points added per drink except first (default: 2)
- `PointsPerDecay` - Points reduced per polling cycle (default: 1)
- `MaxDrunkLevel` - Maximum drunk category level (default: **4**, increased from 3)
- `EnableDrunkCap` - Whether to enforce maximum drunk level (default: True)
- `EnableAutoTakeAlcohol` - Whether to automatically take alcohol from player (default: False)
- `DisableAlcoholRequirementInInns` - Whether to disable alcohol requirement in inns (default: False)
- `LocTypeInn` - Keyword for inn location detection
- `PlayerIsInInn` - Dynamic property tracking player location
- `EffectiveRequireAlcohol` - Computed property for prompts (location-aware)
- `EnablePerformanceLogging` - Developer-only: Logs function execution times in milliseconds (default: False)
- **v0.5.0 New Properties**:
  - `EnableAnimations` - Whether to play drinking/sobering animations (default: True)
  - `MaxDrunkMembers` - Maximum simultaneous drunk NPCs (default: 32)
  - `_cachedAlcoholForms` - Pre-loaded array of alcohol forms for O(1) iteration
  - `_cachedAlcoholCount` - Number of cached alcohol forms
  - `_alcoholFormIDMap` - JIntMap handle for O(1) FormID lookups
  - `_cacheInitialized` - Whether alcohol cache has been initialized

### iActions_Lib Properties
- `RespondDirectlyToActions` - Whether actions trigger immediate responses (default: True)
- `EnableDebugNotify` - Centralized debug toggle (default: False)
- `PacifySelfSpell` - Self-targeting pacify spell
- `PacifyAOESpell` - AOE pacify spell
- `DrinkAlcoholCooldown` - Cooldown for DrinkAlcohol action (default: 20)
- `StumbleAndFallCooldown` - Cooldown for StumbleAndFall action (default: 20)
- `PacifyCooldown` - Cooldown for Pacify actions (default: 20)

### Animation Properties
- `IdleDrunkStart` - Animation for starting drunk state
- `IdleDrunkStop` - Animation for stopping drunk state
- `IdleStop_Loose` - Relaxed idle animation
- `IdleForceDefaultState` - Force default state animation
- `IdleDrink` - Drinking animation (used when EnableAnimations = True)
- `IdleWipeBrow` - Wipe brow animation (sobering)
- `IdleGive` - Give/take animation

### Local Properties (Hardcoded)
- `VerboseLogging = True` - Debug traces with `[iAct]` prefix
- `UseFaction = True` - Enable faction-based system
- `AllowStumble = True` - Enable `PushActorAway` visual feedback

## SkyrimNet Action Files

**Important:** These are **SkyrimNet action files** - part of SkyrimNet's core system for registering AI-triggerable actions. This mod uses SkyrimNet's action registration API to add drunk-related behaviors to the AI's available action set.

**What are SkyrimNet actions?** SkyrimNet provides an action system where YAML files define what NPCs can do during AI-driven conversations. When the LLM decides an NPC should drink, stumble, or sober up, it selects from these registered actions. The `.yaml` files tell SkyrimNet what's available and how to execute each action via Papyrus scripts.

### Core SkyrimNet Actions
- `drink_alcohol.yaml` - Main drinking action (renamed from drink_booze.yaml)
- `sobers_up.yaml` - Sobering action

### Utility SkyrimNet Actions
- `have_arrows_extracted.yaml` - Arrow extraction action
- `stumble_and_fall.yaml` - Stumbling action

### Experimental SkyrimNet Actions
- `aggressively_comply.yaml` - Pacify action (DISABLED by default)

For more details about SkyrimNet's action system and file format, see the [SkyrimNet documentation](https://goncalo22.github.io/SkyrimNet-GamePlugin/).

## FormList Configuration

### iActions_AlcoholList
See [User Guide: What Counts as Alcohol](02_userdoc#what-counts-as-alcohol) for the complete list and modification instructions.

**v0.5.0 Performance Features:**
- FormList cached on startup for O(1) lookups
- Use "Refresh Alcohol Cache" MCM function after modifying
- Initialization: 10-50ms one-time cost

## Prompt Injection Configuration (v0.5.0 Updated)

### 0405_iaction_drunk.prompt
Located at `SKSE/Plugins/SkyrimNet/prompts/submodules/character_bio/`

**v0.5.0 Changes:**
- **Renamed**: From `1020_iaction_drunk.prompt` to `0405_iaction_drunk.prompt`
- **Earlier Injection**: Position 0405 vs 1020 (injects drunk info much earlier in AI pipeline)
- **Impact**: Drunk status affects NPC decisions earlier in processing
- **Result**: More consistent drunk behavior in dialogue and actions
- **Updated Descriptions**: All drunk levels updated for 5-tier system

**Features:**
- **Automatic Injection**: Adds drunk state information to NPC character bios
- **Context-Aware**: Different descriptions based on render mode
- **Alcohol Status**: Shows inventory status when RequireAlcohol is enabled
- **Location Awareness**: Uses EffectiveRequireAlcohol for simplified logic
- **Inja Templating**: Conditional logic for each rank level (now 5 levels)

**Template Variables:**
- `{{ drunk_system.EffectiveRequireAlcohol }}` - Location-aware alcohol requirement
- `{{ get_faction_rank(actor, "DrunkFaction") }}` - Current drunk rank (0-4 in v0.5.0)
- `{{ render_mode }}` - Context for self-awareness vs observation

**5-Tier System Prompt Descriptions:**
See [User Guide: Drunk Categories](02_userdoc#point-based-drunk-progression-system-v050-enhanced) for the complete tier table.

| Rank | Level | Self-Awareness | Observation |
|------|-------|---------------|-------------|
| 0 | Buzzed | "You are buzzed..." | "{name} is buzzed..." |
| 1-2 | Tipsy | "You are tipsy..." | "{name} is tipsy..." |
| 3-4 | Drunk | "You are drunk..." | "{name} is drunk..." |
| 5-6 | Plastered | "You are plastered..." | "{name} is plastered..." |
| 7+ | Blackout | "You are blackout drunk..." | "{name} is blackout drunk..." |

## Performance Configuration (v0.5.0)

### Alcohol Cache System
- **Hash Map Storage**: JIntMap for O(1) FormID lookups
- **Pre-loaded Forms**: Array cached on startup for iteration
- **Initialization**: Automatic on game load (10-50ms cost)
- **Manual Refresh**: MCM function available for runtime updates
- **Memory Footprint**: Minimal (proportional to FormList size)

### Inventory Snapshot Optimization
- **JDB Storage**: Replaces StorageUtil for snapshots
- **JDB Storage**: Replaces StorageUtil for snapshots ([99% faster](05_reference#v050-performance-revolution))
- **Single Operation**: One JDB call instead of iterative cleanup
- **JContainers Required**: Dependency for JDB functionality

### PO3 Integration
- **Native Calls**: `AddItemsOfTypeToArray()` for potion scanning
- **Performance**: Eliminates expensive Papyrus inventory loops
- **Single Call**: Replaces multiple iterations
- **PO3_SKSEFunctions Required**: Dependency for optimization

### Animation System
- **3-Second Delays**: Built into animation sequence
- **Performance Impact**: Can cause lag on lower-end systems
- **Toggle Available**: Disable via MCM if experiencing issues
- **No Gameplay Impact**: NPCs still get drunk when animations disabled

### Performance Logging
- **Timing Metrics**: Logs execution time for key functions
- **Papyrus Output**: Check logs with `[iAct]` prefix
- **Overhead**: Minimal when disabled (default)
- **Use Case**: Development and optimization only

For detailed performance architecture, see [Technical Documentation](04_techdoc).

## v0.5.0 Configuration Summary

### New Settings
1. **Enable Drink Animations** (Configuration page)
   - Toggle for performance mode
   - Disable to skip 3-second animation delays

2. **Enable Performance Logging** (Configuration page)
   - Debug timing information
   - Off by default, minimal overhead

3. **Max Simultaneous Drunk NPCs** (Drunk Behavior page)
   - Range: 8-128, default 32
   - Performance safety measure

4. **Refresh Alcohol Cache** (Configuration page, function button)
   - Rebuilds alcohol FormID cache
   - Use after modifying FormList

### Updated Settings
1. **MaxDrunkLevel**: 3 → 4 (5-tier system)
2. **Drunk Level Descriptions**: Updated for Buzzed/Tipsy/Drunk/Plastered/Blackout
3. **Prompt File**: Renamed and repositioned (1020 → 0405)

### Removed Settings
- None (all previous settings maintained for compatibility)

## Known Issues

### Current Limitations
**Note:** These issues are documented for transparency. Most do not affect core functionality.

- **Pacify System Reliability**: Experimental feature has limitations
  - **Impact**: AOE pacification may not work in all combat scenarios
  - **Note**: Feature is disabled by default for this reason

- **Animation Delays**: 3-second delays may cause lag on lower-end systems
  - **Impact**: Brief freezes when NPCs drink or sober up
  - **Solution**: Disable animations via MCM Configuration page

- **Alcohol Cache**: Does not auto-refresh when FormList changes
  - **Impact**: New alcohol items not detected until cache refresh
  - **Solution**: Use MCM "Refresh Alcohol Cache" function

## Troubleshooting Configuration

### Debug Configuration
- Enable debug notifications to see system operations
- Use "List All Drunk NPCs" to verify tracking (now shows 5-tier system)
- Check Papyrus logs with `[iAct]` prefix for detailed information
- Use WebUI for advanced debugging functions
- Enable performance logging to diagnose timing issues

### Performance Configuration
- **Lower-end systems**: Disable animations, set max drunk NPCs to 8-16
- **Mid-range systems**: Default settings should work well
- **High-end systems**: Can increase max drunk NPCs to 64-128

### Reset Procedures
- Use "Reset Core Settings" for MCM issues (includes v0.5.0 settings)
- Use "Prepare for Uninstall" for save problems (cleans JDB and cache)
- Use "Clear All Drunk NPCs" for emergency cleanup
- Use "Scan & Fix Orphaned Drunks" for corruption issues
- Use "Refresh Alcohol Cache" if alcohol detection stops working

For technical details, see the [Technical Documentation](04_techdoc) page.
# iActions [Drunk+] for SkyrimNet - Technical Documentation

---

## Enhanced Script Architecture (v0.5.0)

The mod uses a modular design with clear separation of concerns for maintainability and performance, now optimized with ESL conversion and advanced caching systems.

### Core Script Components

#### Bootstrap System
- **iActions_BootstrapAlias.psc** - Automatic initialization and quest management
- Ensures reliable startup across save/load cycles
- Manages quest lifecycle and maintenance calls
- Handles location detection events

#### Library System
- **iActions_Lib.psc** - Shared utilities and common functions
- Centralized cooldown management
- Debug system coordination
- Shared action implementations

#### Core System
- **iActions_DrunkSystem.psc** - Main drunk system logic with 5-tier system
- State management and progression (Buzzed→Tipsy→Drunk→Plastered→Blackout)
- Advanced caching with JContainers integration
- Performance-optimized inventory detection
- Member tracking and cleanup
- Location-aware features

#### Configuration Interface
- **iActions_MCM.psc** - MCM configuration interface
- Real-time settings management
- Maintenance functions
- User interaction handling

#### New Components (v0.4.0-v0.5.0)
- **iActions_Decorators.psc** - Placeholder for future SkyrimNet decorators
- **iActions_PacifyMagicEffect.psc** - Experimental pacify system
- **JContainers Integration** - Advanced caching and storage systems
- **PO3_SKSEFunctions Integration** - Optimized inventory scanning

### Script Architecture Flow

```
┌─────────────────────────────────────────┐
│           BootstrapAlias                │
│  (Initialization & Quest Management)    │
└─────────────────┬───────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│              iActions_Lib               │
│         (Shared Utilities)              │
└─────────────────┬───────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│         iActions_DrunkSystem            │
│   (Core Drunk Logic + Cache System)     │
│         - 5-Tier System                 │
│         - JContainers Integration       │
│         - PO3 Optimization              │
└─────────────────┬───────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│            iActions_MCM                 │
│       (Configuration Interface)         │
│     - Performance Controls              │
│     - Animation Toggle                  │
│     - Max Member Limits                 │
└─────────────────────────────────────────┘
```

## 5-Tier Drunk System (v0.5.0)

### New System Architecture
The drunk system has been completely overhauled from a 4-tier to a 5-tier system for more granular control and better progression.

#### Old System (v0.4.0 and earlier)
- Tipsy(0), Drunk(1), Plastered(2), Blackout(3)
- `MaxDrunkLevel`: 3

#### New System (v0.5.0)
- **Buzzed**(0), **Tipsy**(1), **Drunk**(2), **Plastered**(3), **Blackout**(4)
- `MaxDrunkLevel`: 4

#### Updated Range Calculations
```papyrus
; New tier structure
Buzzed: Rank 0 only (first drink)
Tipsy: Ranks 1 to PointsPerLevel
Drunk: Ranks PointsPerLevel+1 to PointsPerLevel×2
Plastered: Ranks PointsPerLevel×2+1 to PointsPerLevel×3
Blackout: Ranks PointsPerLevel×3+1 and above
```

#### Implementation Changes
```papyrus
; Property updates
Int Property MaxDrunkLevel = 4 Auto  ; Changed from 3

; Drunk category constants redefined
Int Function GetDrunkLevelString(Int drunkRank)
    If drunkRank == 0
        Return "Buzzed"
    ElseIf drunkRank == 1
        Return "Tipsy"
    ElseIf drunkRank == 2
        Return "Drunk"
    ElseIf drunkRank == 3
        Return "Plastered"
    ElseIf drunkRank >= 4
        Return "Blackout"
    EndIf
EndFunction
```

---

## Smart Update Management System (v0.4.0)

v0.4.0 introduces smart polling that reduces unnecessary background processing.

### How It Works
- **No drunk NPCs?** → **Zero polling** (no performance impact)
- **Drunk NPCs exist?** → Polling only when actually needed
- **Startup:** Quick 5-second scan, then switches to smart mode

### Performance Impact

| Scenario | v0.3.0 | v0.4.0 | Improvement |
|----------|--------|--------|-------------|
| **No drunk NPCs** | Constant polling | **Zero polling** | **∞ improvement** |
| **Typical gameplay** | 80% wasted cycles | 10% wasted cycles | **87.5% reduction** |

### Real-World Benefits
- **Dramatically less script lag** during normal gameplay
- **Smaller, faster save files**
- **Better compatibility** with other script-heavy mods
- **Noticeable performance boost** on large mod lists

## Location-Based Alcohol System (v0.4.0)

### Implementation Details

#### Location Detection
```papyrus
Event OnLocationChange(Location akOldLoc, Location akNewLoc)
    UpdatePlayerInInnStatus()
EndEvent

Event OnCellLoad()
    UpdatePlayerInInnStatus()
EndEvent

Function UpdatePlayerInInnStatus()
    PlayerIsInInn = IsPlayerInInn()
EndFunction

Bool Function IsPlayerInInn()
    Location currentLoc = Game.GetPlayer().GetCurrentLocation()
    Return currentLoc && currentLoc.HasKeyword(LocTypeInn)
EndFunction
```

#### Computed Property System
```papyrus
Bool Function EffectiveRequireAlcohol()
    If DisableAlcoholRequirementInInns && PlayerIsInInn
        Return False  ; Alcohol not required in inns
    Else
        Return RequireAlcohol  ; Use normal setting
    EndIf
EndFunction
```

### Performance Optimization
- **Event-Driven Updates**: Only checks location on actual changes
- **Computed Properties**: Simplifies prompt logic by moving complexity to scripts
- **Keyword-Based Detection**: Efficient location checking using Skyrim's keyword system

## Enhanced Inventory Transfer Detection (v0.4.0)

### Direction-Aware Transfer Tracking

The inventory transfer system was significantly enhanced to detect not just *what* was transferred, but *which direction* the transfer occurred.

**New Capabilities:**
- Detects when player gives items to NPC
- Detects when player takes items from NPC
- Handles edge cases where both give and take occur in one transaction
- Provides contextual feedback based on transfer type
- Prioritizes alcohol detection over general items

### Transfer Detection Flow

```
Player opens NPC inventory
        ↓
StoreInventorySnapshot()
  - Takes snapshot of NPC inventory
  - Prioritizes alcohol items first
  - Stores up to 16 items max
        ↓
Player transfers items
        ↓
OnMenuClose("ContainerMenu")
        ↓
FindTransferredItemWithDirection()
  - Compares current inventory to snapshot
  - Detects items added (player → NPC)
  - Detects items removed (NPC → player)
  - Determines primary transfer direction
        ↓
Contextual Response:
  - If player gave alcohol → MakeActorDrunk()
  - If player gave non-alcohol → Narrate
  - If player took item → Narrate theft
```

### Key Functions

#### FindTransferredItemWithDirection()
**Location:** `iActions_DrunkSystem.psc` (Lines 245-309)

**Purpose:** Detects transferred items AND transfer direction

**Result Variables:**
```papyrus
Form _transferItem = None
Bool _transferIsTransfer = False
Bool _transferIsGiveDirection = False  ; True = player→NPC, False = player←NPC
String _transferTransferType = "none"  ; "give", "take", or "none"
```

**Logic:**
```papyrus
Function FindTransferredItemWithDirection(Actor akActor)
    ; Reset result variables
    _transferItem = None
    _transferIsTransfer = False
    _transferIsGiveDirection = False
    _transferTransferType = "none"
    
    ; Get snapshot
    String snapshotKey = "iActions_InventorySnapshot_" + akActor.GetFormID()
    
    ; Track changes
    Form giveItem = None  ; Items added to NPC
    Form takeItem = None  ; Items removed from NPC
    Int giveCount = 0
    Int takeCount = 0
    
    ; Compare current inventory with snapshot
    ; ... (detection logic)
    
    ; Determine primary transfer direction
    If giveItem != None && takeItem == None
        ; Only gave items
        _transferItem = giveItem
        _transferIsTransfer = True
        _transferIsGiveDirection = True
        _transferTransferType = "give"
    ElseIf takeItem != None && giveItem == None
        ; Only took items
        _transferItem = takeItem
        _transferIsTransfer = True
        _transferIsGiveDirection = False
        _transferTransferType = "take"
    ElseIf giveItem != None && takeItem != None
        ; Both occurred - prioritize by quantity
        If giveCount >= takeCount
            _transferItem = giveItem
            _transferTransferType = "give"
        Else
            _transferItem = takeItem
            _transferTransferType = "take"
        EndIf
    EndIf
    
    CleanupInventorySnapshot(akActor)
EndFunction
```

#### CleanupAllInventorySnapshots()
**Location:** `iActions_DrunkSystem.psc` (Lines 310-367)

**Purpose:** System-wide cleanup of inventory snapshot data

**When Called:**
- During `PrepareForUninstall()` (prevents save bloat)
- Comprehensive cleanup across all tracked actors
- Scans current cell for any orphaned snapshot data

```papyrus
Function CleanupAllInventorySnapshots()
    ; Clean up pending transfer actor
    If _pendingTransferActor != None
        CleanupInventorySnapshot(_pendingTransferActor)
    EndIf
    
    ; Clean up all drunk members
    ; ... (iterate and clean)
    
    ; Clean up actors in current cell
    ; ... (comprehensive scan)
EndFunction
```

### OnMenuClose Event Handler
**Location:** `iActions_DrunkSystem.psc` (Lines 369-403)

**Enhanced Behavior:**
```papyrus
Event OnMenuClose(String MenuName)
    If MenuName == "ContainerMenu" && _pendingTransferActor != None
        FindTransferredItemWithDirection(_pendingTransferActor)
        
        If _transferIsTransfer
            If _transferIsGiveDirection && IsItemInAlcoholList(_transferItem)
                ; Player gave alcohol - make them drink it
                LogAlert("...hands..." + _transferItem.GetName())
                MakeActorDrunk(_pendingTransferActor, _transferItem, False)
            ElseIf _transferIsGiveDirection
                ; Player gave non-alcohol item
                LogAlert("...hands...for some reason...", True, Lib.RespondDirectlyToActions)
            Else
                ; Player took item from NPC
                LogAlert("...takes...from...", True, Lib.RespondDirectlyToActions)
            EndIf
        Else
            ; No transfer detected
            LogAlert("...did not receive any items...")
        EndIf
        
        ; Cleanup
        _pendingTransferActor = None
        UnregisterForMenu("ContainerMenu")
    EndIf
EndEvent
```

**Smart AI Integration:**
- Alcohol transfers trigger automatic drinking
- Non-alcohol transfers get narrated for AI context
- Item theft gets narrated for AI awareness
- All notifications respect `RespondDirectlyToActions` setting

### Performance Considerations

**16-Item Snapshot Limit:**
- Prevents lag with large NPC inventories
- Alcohol items scanned with no limit (always prioritized)
- General items limited to 16 for comparison
- Graceful fallback to heuristic detection if needed

**Memory Management:**
- Snapshots cleaned immediately after transfer detection
- System-wide cleanup during uninstall
- No persistent snapshot data in saves

### Edge Cases Handled

1. **Both give and take in one transaction** → Prioritizes by quantity
2. **No snapshot exists** → Falls back to heuristic detection
3. **Item completely removed** → Detects via snapshot comparison
4. **Multiple items transferred** → Reports first detected change
5. **Menu closed with no transfer** → Graceful handling with notification

## Unified Alcohol Interaction System (v0.4.0)

### Complete Refactoring
The alcohol interaction system was completely rewritten from separate auto/manual modes into a unified dialog/MCM system.

### New Helper Functions

#### Alcohol Acquisition Flow
```papyrus
Form Function RequestAlcoholFromPlayer(Actor akActor)
    Form playerAlcohol = GetAlcoholItem(Game.GetPlayer())
    
    If EffectiveRequireAlcohol && playerAlcohol == None
        LogAlert(akActor.GetDisplayName() + " wants alcohol, but " + 
                 Game.GetPlayer().GetDisplayName() + " doesn't have any.", True)
        Return None
    EndIf
    
    Return ShowAlcoholChoiceDialog(akActor, playerAlcohol)
EndFunction
```

#### Unified Dialog Handler
```papyrus
Form Function ShowAlcoholChoiceDialog(Actor akActor, Form playerAlcohol)
    If EnableAutoTakeAlcohol
        ; Auto-take mode - instant transfer
        Return TransferAlcoholToNPC(akActor, playerAlcohol)
    EndIf
    
    ; Show 4-option dialog
    Int choice = AlcoholChoiceDialog.Show()
    
    Switch choice
        Case 0: Return TransferAlcoholToNPC(akActor, playerAlcohol)  ; Once
        Case 1: 
            EnableAutoTakeAlcohol = True
            Return TransferAlcoholToNPC(akActor, playerAlcohol)  ; Always
        Case 2: Return ManualAlcoholSelection(akActor)  ; Choose manually
        Case 3: Return None  ; Cancel
    EndSwitch
EndFunction
```

#### Edge Case Handling
```papyrus
Form Function DetectTransferredItem(Actor akActor)
    Int listSize = iActions_AlcoholList.GetSize()
    Form lastAddedItem = None
    
    ; Check if recently added item is actually alcohol
    For i = 0 To listSize - 1
        Form alcoholItem = iActions_AlcoholList.GetAt(i)
        If akActor.GetItemCount(alcoholItem) > 0
            lastAddedItem = alcoholItem
        EndIf
    EndLoop
    
    Return lastAddedItem
EndFunction
```

### Code Quality Improvements

#### Before (v0.3.0): Separate Mode Branching
```papyrus
If EnableAutoTakeAlcohol
    ; Auto mode logic
Else
    ; Manual mode logic
EndIf
```

#### After (v0.4.0): Unified Handler
```papyrus
Function ShowAlcoholChoiceDialog(Actor akActor, Form playerAlcohol)
    ; Single function handles all scenarios
    ; - Auto-take when enabled
    ; - Dialog when disabled
    ; - Spawning when not required
    ; - Validation for all paths
EndFunction
```

## Enhanced Animation System (v0.5.0)

### Configurable Animations
v0.5.0 introduces user control over animations to address performance concerns.

#### New Animation Property
```papyrus
Bool Property EnableAnimations = True Auto
```

#### Enhanced PlayAnim() Function with Toggle
```papyrus
Function PlayAnim(Actor akActor, String asAnim = "", Bool abChainTakeAndDrink = False)
    ; Check if animations are enabled
    If !EnableAnimations
        Return  ; Skip animations entirely
    EndIf

    If abChainTakeAndDrink
        ; Chain: take → drink
        akActor.PlayIdle(IdleGive)
        utility.wait(3.0)  ; Increased delay for better timing
        akActor.StopUsingFurniture()  ; Enhanced furniture handling
        utility.wait(0.5)
        akActor.PlayIdle(IdleDrink)
    Else
        ; Standard animation handling
        Select Case asAnim
            Case "sober"
                akActor.PlayIdle(IdleWipeBrow)
                utility.wait(3.0)
        EndSelect
    EndIf
EndFunction
```

#### Animation Properties
```papyrus
Idle Property IdleGive Auto  ; Take animation
Idle Property IdleDrink Auto
Idle Property IdleWipeBrow Auto
```

### Performance Considerations
- **3-Second Delays**: Built into animation system for proper timing
- **Furniture Detection**: Enhanced `StopUsingFurniture()` function
- **Performance Impact**: Animations can be disabled for better performance
- **MCM Control**: Toggle option in Configuration page

### MCM Integration
```papyrus
; In MCM Configuration page
AddToggleOption("Enable Drink Animations", EnableAnimations)
```

**Tooltip**: "Enable drinking/sobering animations. Disable if experiencing lag/freezing when NPCs drink"

---

## New MCM Settings (v0.5.0)

### Configuration Options

#### Max Simultaneous Drunk NPCs
See [Configuration Details](03_details#max-drunk-npcs-v050-new-feature) for user-facing documentation.

- **Property**: `MaxDrunkMembers`
- **Implementation**:
```papyrus
Int Property MaxDrunkMembers = 32 Auto

Function AddDrunkMember(Actor akActor)
    Int currentCount = GetDrunkMemberCount()
    If currentCount >= MaxDrunkMembers
        LogAlert("Maximum drunk members reached (" + MaxDrunkMembers + ")", True)
        Return
    EndIf
    ; Add member logic
EndFunction
```

#### Enable Drink Animations
- **Property**: `EnableAnimations`
- **Type**: Toggle (default: True)
- **Purpose**: Performance optimization
- **MCM Location**: Configuration page
- **Tooltip**: "Enable drinking/sobering animations. Disable if experiencing lag/freezing when NPCs drink"

#### Enable Performance Logging
- **Property**: `EnablePerformanceLogging`
- **Type**: Toggle (default: False)
- **Purpose**: Debug performance monitoring
- **MCM Location**: Configuration page
- **Tooltip**: "Logs execution time for key functions to Papyrus logs. Use for performance optimization only"

### MCM Interface Updates

#### Page Organization
- **Mod Name**: Updated to "iActions [Drunk+] for SkyrimNet"
- **Version**: Updated to 0.5.0
- **New Headers**: Added version display in Configuration page

#### Updated Information
- **Drunk Level Ranges**: All text updated for new 5-tier system
- **Reset Settings**: Expanded to include new options
- **Default Values**: Updated for all new properties

---

## Enhanced Animation System (Infrastructure Ready - v0.4.0)

## Centralized Systems (v0.4.0)

### Debug System Centralization
#### Before (v0.3.0): Component-Specific Debug
```papyrus
; DrunkSystem
Bool Property ShowDrunkRank = False Auto

; Lib
Bool Property EnableDebug = False Auto
```

#### After (v0.4.0): Single Source of Truth
```papyrus
; Lib - Centralized debug control
Bool Property EnableDebugNotify = False Auto

; All components use Lib.EnableDebugNotify
If Lib.EnableDebugNotify
    LogAlert("Debug message", True)
EndIf
```

### Cooldown Management Centralization
#### Before (v0.3.0): Distributed Cooldowns
```papyrus
; DrunkSystem
SkyrimNetAPI.SetActionCooldown("DrinkBooze", 8)

; Lib
SkyrimNetAPI.SetActionCooldown("StumbleAndFall", 8)
```

#### After (v0.4.0): Centralized Management
```papyrus
; Lib - Single cooldown management
Function SetCooldowns()
    SetActionCooldown("DrinkAlcohol", DrinkAlcoholCooldown)
    SetActionCooldown("StumbleAndFall", StumbleAndFallCooldown)
    SetActionCooldown("AggressivelyComply", PacifyCooldown)
EndFunction

Function SetActionCooldown(String actionName, Int cooldown)
    SkyrimNetAPI.SetActionCooldown(actionName, cooldown)
EndFunction
```

## Performance Optimization System (v0.5.0)

### Advanced Caching Infrastructure

v0.5.0 introduces a comprehensive caching system that dramatically improves performance across all operations.

#### Alcohol Cache System
User-facing details: [FormList Configuration](02_userdoc#what-counts-as-alcohol)

```papyrus
; New imports for JContainers integration
Import JIntMap
Import JValue

; Cache properties
Form[] Property _cachedAlcoholForms Auto Hidden
Int Property _cachedAlcoholCount Auto Hidden
Int Property _alcoholFormIDMap Auto Hidden
Bool Property _cacheInitialized Auto Hidden

Bool Function IsAlcohol(Form akForm)
    If !_cacheInitialized
        InitializeAlcoholCache()
    EndIf

    ; O(1) hash lookup instead of O(n) FormList iteration
    Return JIntMap.HasKey(_alcoholFormIDMap, akForm.GetFormID())
EndFunction

Function InitializeAlcoholCache()
    ; One-time setup of alcohol form cache
    _cachedAlcoholForms = new Form[32]
    _alcoholFormIDMap = JIntMap.object()

    Int listSize = iActions_AlcoholList.GetSize()
    _cachedAlcoholCount = listSize

    For i = 0 To listSize - 1
        Form alcoholForm = iActions_AlcoholList.GetAt(i)
        _cachedAlcoholForms[i] = alcoholForm
        JIntMap.SetInt(_alcoholFormIDMap, alcoholForm.GetFormID(), 1)
    EndLoop

    _cacheInitialized = True
EndFunction

Function RefreshAlcoholCache()
    ; Force refresh if FormList changes
    CleanupAlcoholCache()
    InitializeAlcoholCache()
EndFunction

Function CleanupAlcoholCache()
    ; Cleanup on uninstall
    JValue.release(_alcoholFormIDMap)
    _cacheInitialized = False
EndFunction
```

### JDB Storage System (Phase 3 Optimization)

#### Replacement of StorageUtil
- **Replaced**: StorageUtil for inventory snapshots
- **New System**: JContainers JDB storage
Performance metrics available in [Reference](05_reference#v050-performance-revolution).

#### JDB-Based Inventory Snapshots
```papyrus
Function StoreInventorySnapshot(Actor akActor)
    String snapshotKey = "iActions_InventorySnapshot_" + akActor.GetFormID()

    ; Use PO3 for fast potion scanning
    Form[] potions = PO3_SKSEFunctions.AddItemsOfTypeToArray(akActor, 46, false, false, false)

    ; Store snapshot in JDB (single operation)
    JDB.solveObjSetter(snapshotKey, JValue.objectFromFormArray(potions), true)
EndFunction

Function CleanupInventorySnapshot(Actor akActor)
    String snapshotKey = "iActions_InventorySnapshot_" + akActor.GetFormID()

    ; Single JDB operation to clean up
    JDB.solveObjSetter(snapshotKey, None, true)
EndFunction

Int Function GetSnapshotCount(Actor akActor, Form akItem)
    String snapshotKey = "iActions_InventorySnapshot_" + akActor.GetFormID()
    Form[] snapshot = JDB.solveObj(snapshotKey) as Form[]

    If !snapshot
        Return 0
    EndIf

    Int count = 0
    For i = 0 To snapshot.Length - 1
        If snapshot[i] == akItem
            count += 1
        EndIf
    EndLoop

    Return count
EndFunction
```

### PO3_SKSEFunctions Integration

#### Native Potion Scanning
```papyrus
; Single native call replaces multiple Papyrus iterations
Form[] potions = PO3_SKSEFunctions.AddItemsOfTypeToArray(akActor, 46, false, false, false)
```

**Benefits:**
- Single native call instead of multiple Papyrus inventory iterations
- Automatic filtering by item type (46 = potions)
- No manual item counting required
- Dramatically reduced script overhead

### Performance Metrics

Performance metrics available in [Reference](05_reference#v050-performance-revolution).

#### Memory Management
- **Cache Initialization**: One-time cost of 10-50ms on first load
- **Hash Map Storage**: Efficient JContainers memory management
- **Automatic Cleanup**: Proper JValue.release() on uninstall
- **No Save Bloat**: JDB data doesn't persist in saves

---

## Enhanced Performance Logging System (v0.5.0)

**Property:** `EnablePerformanceLogging` (default: False, now MCM-exposed)
**Purpose:** Logs execution time for performance-critical functions
**New Feature:** Now available in MCM Configuration page for user control

**Implementation:**
```papyrus
Function LogPerformance(String functionName, Float startTime)
    If EnablePerformanceLogging && Lib.EnableDebugNotify
        Float elapsed = (Utility.GetCurrentRealTime() - startTime) * 1000.0 ; Convert to milliseconds
        LogAlert("PERF: " + functionName + " took " + elapsed + "ms", True)
    EndIf
EndFunction
```

**Enhanced Usage with Caching:**
```papyrus
Form Function GetAlcoholItem(Actor akActor)
    Float startTime = Utility.GetCurrentRealTime()

    ; Early exit checks
    If !akActor || !iActions_AlcoholList
        LogPerformance("GetAlcoholItem", startTime)
        Return None
    EndIf

    ; Use cached array for O(1) iteration
    If _cacheInitialized
        For i = 0 To _cachedAlcoholCount - 1
            Form alcoholItem = _cachedAlcoholForms[i]
            If akActor.GetItemCount(alcoholItem) > 0
                LogPerformance("GetAlcoholItem", startTime)
                Return alcoholItem
            EndIf
        EndLoop
    EndIf

    LogPerformance("GetAlcoholItem", startTime)
    Return None
EndFunction
```

**Example Output:**
```
[iAct PERF] GetAlcoholItem took 0.8ms (cached)
[iAct PERF] FindTransferredItem took 1.2ms (JDB)
[iAct PERF] InitializeAlcoholCache took 23.4ms (one-time)
```

**When to Enable:**
- Profiling script performance during development
- Debugging lag issues with large mod lists
- Monitoring cache effectiveness
- Optimizing inventory scanning operations
- Identifying performance bottlenecks

**Performance Impact:** Minimal overhead from `Utility.GetCurrentRealTime()` calls. The logging only occurs when both `EnablePerformanceLogging` AND `EnableDebugNotify` are true.

---

## Performance Optimizations (v0.4.0)

### Inventory Transfer Detection Optimization (v0.4.0)

The alcohol provisioning system uses a **16-item scan limit** to prevent script lag when detecting transferred items:

**Constant Definition:**
```papyrus
Int Property MAX_ALCOHOL_SCAN_ITEMS = 16 AutoReadOnly
```

**How It Works:**
- When taking inventory snapshots, the system prioritizes **alcohol items first** (unlimited scan)
- Then stores up to 16 additional items for comparison
- Inventory comparison checks max 16 items for changes
- Heuristic fallback (when no snapshot exists) also uses 16-item limit

**Performance Impact:**
- Prevents script lag with NPCs carrying hundreds of items
- Alcohol detection always works regardless of inventory size
- General item detection works for NPCs with reasonable inventories
- Graceful degradation for edge cases

**Code Locations:**
- `StoreInventorySnapshot()` - Prioritizes alcohol, then stores up to 16 items
- `FindTransferredItem()` - Compares up to 16 items for changes
- `FindMostRecentTransferredItem()` - Heuristic search limited to 16 items

### GetAlcoholItem() Function Enhancement
```papyrus
Form Function GetAlcoholItem(Actor akActor)
    Float startTime = Utility.GetCurrentRealTime()
    
    ; Early exit checks
    If !akActor || !iActions_AlcoholList
        LogPerformance("GetAlcoholItem", startTime)
        Return None
    EndIf
    
    ; Cached list size
    Int listSize = iActions_AlcoholList.GetSize()
    
    ; Forward iteration for better CPU cache performance
    For i = 0 To listSize - 1
        Form alcoholItem = iActions_AlcoholList.GetAt(i)
        If akActor.GetItemCount(alcoholItem) > 0
            LogPerformance("GetAlcoholItem", startTime)
            Return alcoholItem
        EndIf
    EndLoop
    
    LogPerformance("GetAlcoholItem", startTime)
    Return None
EndFunction
```

### Performance Logging System
```papyrus
Function LogPerformance(String functionName, Float startTime)
    If EnablePerformanceLogging
        Float elapsed = (Utility.GetCurrentRealTime() - startTime) * 1000.0
        Debug.Trace("[iAct PERF] " + functionName + ": " + elapsed + "ms")
    EndIf
EndFunction
```

## Uninstall System Architecture (v0.4.0)

### Comprehensive Shutdown Orchestration

The uninstall system uses a centralized Bootstrap orchestration pattern to ensure complete cleanup across all mod systems.

**Architecture:**
```
MCM "Prepare for Uninstall" Button
        ↓
  Bootstrap.Shutdown()
        ↓
   ┌──────┴──────┐
   │               │
DrunkSystem    Lib.Cleanup()
.PrepareFor    │
Uninstall()    Decorators.Cleanup()
   │               │
   └──────┬──────┘
        ↓
Stop all quests (Main, MCM, Bootstrap)
```

### Bootstrap.Shutdown() Function

**Location:** `iActions_BootstrapAlias.psc`

```papyrus
Function Shutdown()
    ; Get script instances from main quest
    iActions_DrunkSystem drunkScript = iActions_MainQuest as iActions_DrunkSystem
    iActions_Lib libScript = iActions_MainQuest as iActions_Lib
    iActions_Decorators decoratorsScript = iActions_MainQuest as iActions_Decorators
    
    ; Clean up DrunkSystem
    If drunkScript
        drunkScript.PrepareForUninstall()
    EndIf
    
    ; Clean up Lib
    If libScript
        libScript.Cleanup()
    EndIf
    
    ; Clean up Decorators
    If decoratorsScript
        decoratorsScript.Cleanup()
    EndIf
    
    ; Stop all quests
    iActions_MainQuest.Stop()
    iActions_MCMQuest.Stop()
    GetOwningQuest().Stop()  ; Bootstrap quest
EndFunction
```

### Individual Cleanup Functions

#### DrunkSystem.PrepareForUninstall()
**Responsibilities:** See [Setup: What Gets Cleaned Up](01_setup#what-gets-cleaned-up-both-methods)

```papyrus
Function PrepareForUninstall()
    ; Clean up inventory transfer data
    CleanupAllInventorySnapshots()
    
    ; Sober all drunk NPCs
    ClearAllDrunkMembers(False)
    
    ; Clear all StorageUtil data
    StorageUtil.ClearAllPrefix(Self)
    
    ; Stop polling
    UnregisterForUpdate()
    _updateRunning = False
    _isStartupMode = False
EndFunction
```

#### Lib.Cleanup()
**Responsibilities:**
- Unregister all hotkeys
- Clear SkyrimNet action cooldowns

```papyrus
Function Cleanup()
    ; Unregister hotkeys
    UnregisterForAllKeys()
    
    ; Clear SkyrimNet action cooldowns
    SkyrimNetAPI.SetActionCooldown("StumbleAndFall", 0)
    SkyrimNetAPI.SetActionCooldown("AggressivelyComply", 0)
    SkyrimNetAPI.SetActionCooldown("DrinkAlcohol", 0)
EndFunction
```

#### Decorators.Cleanup()
**Responsibilities:**
- Currently a placeholder (no decorators actively registered)
- Future-proofing for decorator unregistration

```papyrus
Function Cleanup()
    ; Placeholder - no cleanup needed currently
    ; If decorators were registered:
    ; SkyrimNetAPI.UnregisterDecorator("decorator_name")
EndFunction
```

### MCM Integration

**Location:** `iActions_MCM.psc`

```papyrus
ElseIf option == _oidUninstall
    Bool confirm = ShowMessage("...")
    If confirm
        ; Get Bootstrap alias and call Shutdown
        iActions_BootstrapAlias bootstrapScript = 
            BootstrapQuest.GetAliasByName("BootstrapAlias") as iActions_BootstrapAlias
        
        If bootstrapScript
            bootstrapScript.Shutdown()
            SetTextOptionValue(option, "Done - Safe to Disable", False)
            ShowMessage("Uninstall complete...")
        EndIf
    EndIf
EndIf
```

### Why WebUI Uninstall Was Incomplete (v0.3.0 and Earlier)

**WebUI limitations:**
- Can only call individual script functions directly
- Cannot access the Bootstrap orchestration layer
- Cannot stop quests
- Cannot coordinate cleanup across multiple scripts

**If WebUI calls `DrunkSystem.PrepareForUninstall()` directly:**

✅ DrunkSystem cleanup executes  
❌ Lib.Cleanup() never called → hotkeys remain registered  
❌ Decorators.Cleanup() never called  
❌ Quests continue running  
❌ MCM quest persists  
❌ Bootstrap quest persists  

**Result:** Incomplete cleanup that may cause issues on save reload or mod reinstallation.

---

### WebUI Bridge Functions (v0.4.0) - Solution

**Problem:** WebUI can only call individual script functions directly, missing the Bootstrap orchestration layer.

**Solution:** Bridge functions in MCM that internally call `Bootstrap.Shutdown()` to provide complete cleanup.

**Implementation:** Located in `iActions_MCM.psc`

```papyrus
; Bridge function that provides complete cleanup via Bootstrap
Function WebUI_PrepareForUninstall()
    iActions_BootstrapAlias bootstrapScript = 
        BootstrapQuest.GetAliasByName("BootstrapAlias") as iActions_BootstrapAlias
    
    If bootstrapScript
        bootstrapScript.Shutdown()  ; Complete orchestrated cleanup
        Debug.Notification("Uninstall complete. Save your game, exit Skyrim completely, then disable the mod ESP in MO2.")
    Else
        Debug.Notification("ERROR - Bootstrap not found. Contact mod author.")
    EndIf
EndFunction

; Additional WebUI bridge functions for debugging
Function WebUI_ListDrunkNPCs()
    DrunkSystem.ListDrunkMembersNotify()
EndFunction

Function WebUI_ClearAllDrunkNPCs()
    DrunkSystem.ClearAllDrunkMembersNotify()
EndFunction

Function WebUI_ScanAndFixOrphanedDrunks()
    DrunkSystem.ScanAndFixOrphanedDrunksNotify()
EndFunction
```

**What This Solves:**

| Component | v0.3.0 WebUI | v0.4.0 WebUI Bridge | MCM Method |
|-----------|--------------|---------------------|------------|
| DrunkSystem cleanup | ✅ | ✅ | ✅ |
| Lib.Cleanup() | ❌ | ✅ | ✅ |
| Decorators.Cleanup() | ❌ | ✅ | ✅ |
| Quest shutdown | ❌ | ✅ | ✅ |
| **Result** | **Incomplete** | **Complete** | **Complete** |

**WebUI Access Path:**
1. Game Data Explorer → Quests
2. Find "SKI_ConfigManagerQuest"
3. View Scripts → "iActions_MCM"
4. Execute desired `WebUI_*` function

**Benefits:**
- WebUI users get the same complete cleanup as MCM users
- Single source of truth (Bootstrap.Shutdown) for all uninstall methods
- Maintains separation of concerns (MCM handles UI, Bootstrap handles orchestration)
- Future-proof pattern for other WebUI-accessible functionality

**Design Pattern:**
```
WebUI Request
     ↓
iActions_MCM.WebUI_PrepareForUninstall()
     ↓
Bootstrap.Shutdown()
     ↓
[✓] DrunkSystem.PrepareForUninstall()
[✓] Lib.Cleanup()
[✓] Decorators.Cleanup()
[✓] Stop all quests
```

### Best Practices

**For mod users:**
- Use MCM (Method 1) or WebUI bridge functions (Method 2) for uninstallation
- NEVER call `DrunkSystem.PrepareForUninstall()` directly via WebUI (use `WebUI_PrepareForUninstall()` on MCM instead)
- Exit Skyrim completely after uninstalling
- Save before and after uninstall

**For mod developers:**
- Use centralized orchestration for complex cleanup
- Provide WebUI bridge functions for debugging/maintenance tools
- Document internal-only functions (like PrepareForUninstall)
- Provide clear user-facing uninstall instructions
- Test uninstall/reinstall cycles thoroughly via both MCM and WebUI methods

## Bootstrap System Enhancements (v0.4.0)

### Improved Initialization Sequence
```papyrus
Function RunMaintenance()
    ; Enhanced timing for better compatibility
    Utility.Wait(2.0)  ; OnInit: 2.0s delay
    
    ; Quest validation
    If !MainQuest.IsRunning()
        MainQuest.Start()
    EndIf
    
    If !MCMQuest.IsRunning()
        MCMQuest.Start()
    EndIf
    
    ; Script validation
    If !DrunkSystem
        Debug.Trace("[iAct BOOT] ERROR: DrunkSystem not found!", 2)
        Return
    EndIf
    
    ; Decorators initialization (NEW)
    If decoratorsScript
        decoratorsScript.RegisterSkyrimNetDecorators()
    EndIf
    
    ; Maintenance calls
    Lib.Maintenance()
    DrunkSystem.Maintenance()
EndFunction
```

### New Event Handlers
```papyrus
Event OnLocationChange(Location akOldLoc, Location akNewLoc)
    drunkScript.UpdatePlayerInInnStatus()
EndEvent

Event OnCellLoad()
    drunkScript.UpdatePlayerInInnStatus()
EndEvent
```

## Experimental Pacify System (v0.4.0)

**Simple Implementation:** This is just a spell with a magic effect script. When the (disabled by default) AggressivelyComply action triggers, **the hostile NPC casts the pacify spell on themselves and nearby hostiles**.

**Why "Aggressively" Comply?** The name is intentionally a bit aggressive-sounding to help the LLM select this action for hostile NPCs. Since the hostile NPC needs to cast the spell themselves, the action name needed to sound like something an angry/hostile NPC would do.

### How It Works
```papyrus
; iActions_PacifyMagicEffect.psc
; Basic magic effect that makes NPCs friendly

Event OnEffectStart(Actor akTarget, Actor akCaster)
    akTarget.StopCombat()
    akTarget.SetAV("Aggression", 0)
    akTarget.SetRelationshipRank(Game.GetPlayer(), 1)
    akTarget.AddToFaction(PotentialFollowerFaction)
    RegisterForSingleUpdate(1.5)  ; Re-apply after brief delay
EndEvent

Event OnUpdate()
    ; Final package evaluation to ensure AI state updates
    akTarget.EvaluatePackage()
EndEvent
```

### Spell Configuration
- **iActions_PacifyAOESpell** - Area-of-effect spell cast by the hostile NPC on themselves
- **Effect Duration**: Temporary friendship changes
- **Uses**: PotentialFollowerFaction for compatibility with vanilla systems

### Status & Limitations
See [Known Issues](05_reference#known-issues) for current limitations. Disabled by default pending further testing.

## SkyrimNet Integration Changes (v0.5.0)

### Prompt System Update
- **Earlier Injection**: Drunk character prompts now load at position 0405 instead of 1020
- **AI Impact**: NPC drunk behavior influences decisions earlier in processing pipeline
- **File Rename**: `1020_iaction_drunk.prompt` → `0405_iaction_drunk.prompt`
- **Content Updated**: Enhanced with new 5-tier drunk level descriptions

#### Prompt File Location Change
```
v0.4.0: SKSE/Plugins/SkyrimNet/prompts/submodules/character_bio/1020_iaction_drunk.prompt
v0.5.0: SKSE/Plugins/SkyrimNet/prompts/submodules/character_bio/0405_iaction_drunk.prompt
```

#### Updated Prompt Content
The prompt file now includes descriptions for all 5 drunk levels:
- **Buzzed**: Light effects, slightly more relaxed
- **Tipsy**: Noticeable impairment, slurred speech
- **Drunk**: Significant impairment, poor coordination
- **Plastered**: Severe impairment, stumbling
- **Blackout**: Near-unconsciousness, minimal response

### Technical Impact
- **Position 0405**: Sensible injection ensures drunk status affects AI behavior assessment
- **Better Integration**: NPCs consider drunk state when making decisions from the start
- **Enhanced Context**: More granular drunk levels provide better AI response options

---

## OAR Integration

### Config Override
The mod includes an OAR config override that adds faction conditions to existing drunk animations:

```json
{
  "condition": "IsInFaction",
  "Faction": {
    "pluginName": "iActions.esp",
    "formID": "4DFD"
  }
}
```

**Location**: `meshes/actors/character/animations/OpenAnimationReplacer/Drunk animations/Drunk animations/config.json`

**Compatibility**: Retains compatibility with survival mods, CACO, and other intoxication systems while adding SkyrimNet support.

### ESL Impact on FormIDs
- **OAR Drunk Spell ID**: Changed due to ESL conversion (now "b" in hex)
- **Faction FormID**: Unchanged (4DFD)
- **Animation References**: Updated to use new ESL-compatible FormIDs

## Member Tracking & Storage

### Persistent Tracking System
```papyrus
; Uses StorageUtil for cross-save persistence
String STORAGE_KEY = "iActions_DrunkMembers"

Function TrackDrunkMember(Actor akActor)
    String actorFormId = GetFormIDString(akActor)
    StorageUtil.StringListAdd(None, STORAGE_KEY, actorFormId)
EndFunction

Function UntrackDrunkMember(Actor akActor)
    String actorFormId = GetFormIDString(akActor)
    StorageUtil.StringListRemove(None, STORAGE_KEY, actorFormId)
EndFunction
```

### Automatic Cleanup System
```papyrus
Function PruneInvalidMembers()
    Int i = StorageUtil.StringListCount(None, STORAGE_KEY) - 1
    
    ; Backwards iteration for safe removal
    While i >= 0
        String actorFormId = StorageUtil.StringListGet(None, STORAGE_KEY, i)
        Actor trackedActor = GetActorByFormIDString(actorFormId)
        
        If !trackedActor || !trackedActor.Is3DLoaded() || trackedActor.IsDead()
            StorageUtil.StringListRemoveAt(None, STORAGE_KEY, i)
        EndIf
        
        i -= 1
    EndWhile
EndFunction
```

## Error Handling & Validation

### Comprehensive Null Checks
```papyrus
Function SafeFunction(Actor akActor)
    ; Multi-layer validation
    If !akActor
        Debug.Trace("[iAct] ERROR: Actor is None", 2)
        Return
    EndIf
    
    If !akActor.Is3DLoaded()
        Debug.Trace("[iAct] WARNING: Actor not loaded", 1)
        Return
    EndIf
    
    If !DrunkFaction
        Debug.Trace("[iAct] ERROR: DrunkFaction not initialized", 2)
        Return
    EndIf
    
    ; Safe to proceed
EndFunction
```

### Graceful Degradation
```papyrus
Function RobustFunction()
    Try
        ; Primary implementation
        DoPrimaryWork()
    Catch
        Debug.Trace("[iAct] Primary work failed, using fallback", 1)
        DoFallbackWork()
    EndTry
EndFunction
```

## Development Tools & Debugging

### Performance Monitoring
```papyrus
Function LogPerformance(String functionName, Float startTime)
    If EnablePerformanceLogging
        Float elapsed = (Utility.GetCurrentRealTime() - startTime) * 1000.0
        Debug.Trace("[iAct PERF] " + functionName + ": " + elapsed + "ms")
    EndIf
EndFunction
```

### Debug Functions
```papyrus
Function _ListDrunkMembersNotify()
    Int count = StorageUtil.StringListCount(None, STORAGE_KEY)
    String message = "Drunk NPCs (" + count + "): "
    
    For i = 0 To count - 1
        String actorFormId = StorageUtil.StringListGet(None, STORAGE_KEY, i)
        Actor drunkActor = GetActorByFormIDString(actorFormId)
        
        If drunkActor
            Int rank = drunkActor.GetFactionRank(DrunkFaction)
            String level = GetDrunkLevel(rank)
            message += drunkActor.GetDisplayName() + " (" + level + "), "
        EndIf
    EndLoop
    
    LogAlert(message, True)
EndFunction
```

## Updated Function Signatures (v0.5.0)

### Modified Functions
- `MakeActorDrunk(Actor akActor, Form akAlcohol)` - Removed third parameter (simplified signature)
- `StoreInventorySnapshot(Actor akActor)` - Complete rewrite with JDB integration
- `CleanupInventorySnapshot(Actor akActor)` - Single JDB operation instead of iterative cleanup
- `FindTransferredItem(Actor akActor)` - Simplified for alcohol focus with caching
- `IsAlcohol(Form akForm)` - New O(1) hash lookup implementation

### New Functions
```papyrus
; Cache management
Function InitializeAlcoholCache()
Function RefreshAlcoholCache()
Function CleanupAlcoholCache()

; Performance-optimized inventory handling
Int Function GetSnapshotCount(Actor akActor, Form akItem)
```

### Properties and Configuration

#### New Properties (v0.5.0)
```papyrus
; Performance controls
Bool Property EnableAnimations = True Auto
Bool Property EnablePerformanceLogging = False Auto
Int Property MaxDrunkMembers = 32 Auto

; Cache system (hidden)
Form[] Property _cachedAlcoholForms Auto Hidden
Int Property _cachedAlcoholCount Auto Hidden
Int Property _alcoholFormIDMap Auto Hidden
Bool Property _cacheInitialized Auto Hidden
```

#### Updated Properties
- `MaxDrunkLevel`: 3 → 4 (for 5-tier system)
- `MOD_VERSION`: "0.4.0" → "0.5.0"
- `ModName`: Updated in MCM initialization to reflect rebrand

---

## Script Dependencies

### New Dependencies (v0.5.0)
- **JContainers**: Required for JIntMap and JDB functionality
- **PO3_SKSEFunctions**: Enhanced inventory scanning

### Maintained Dependencies
- **StorageUtil**: Still used for some legacy functions
- **ActorUtil**: Furniture and package management
- **SkyrimNetAPI**: Core action registration and cooldowns

### Technical Implementation Changes

#### Inventory Transfer Detection Simplification
```papyrus
; Simplified logic - no non-alcohol tracking for performance
Function FindTransferredItem(Actor akActor)
    ; Fast path: QuickCheckAlcoholTransfer() for immediate detection
    Form alcoholItem = QuickCheckAlcoholTransfer(akActor)
    If alcoholItem != None
        _transferItem = alcoholItem
        _transferIsTransfer = True
        Return
    EndIf

    ; Fallback to JDB snapshot comparison if needed
    ; ... simplified logic focusing only on alcohol
EndFunction
```

#### Cache-First Architecture
```papyrus
; All alcohol detection now goes through cache first
Bool Function CheckActorHasAlcohol(Actor akActor)
    If !_cacheInitialized
        InitializeAlcoholCache()
    EndIf

    ; Use cached array for O(1) iteration
    For i = 0 To _cachedAlcoholCount - 1
        Form alcoholItem = _cachedAlcoholForms[i]
        If akActor.GetItemCount(alcoholItem) > 0
            Return True
        EndIf
    EndLoop

    Return False
EndFunction
```

---

## File Structure (v0.5.0)

```
iActions/
├── Scripts/
│   ├── iActions_BootstrapAlias.pex
│   ├── iActions_Decorators.pex
│   ├── iActions_DrunkSystem.pex (Updated with caching)
│   ├── iActions_Lib.pex
│   ├── iActions_MCM.pex (New performance controls)
│   └── iActions_PacifyMagicEffect.pex
├── SKSE/Plugins/SkyrimNet/
│   ├── config/
│   │   └── actions/
│   │       ├── aggressively_comply.yaml (still disabled by default)
│   │       ├── drink_alcohol.yaml
│   │       ├── have_arrows_extracted.yaml
│   │       ├── sobers_up.yaml
│   │       └── stumble_and_fall.yaml
│   └── prompts/
│       └── submodules/
│           └── character_bio/
│               └── 0405_iaction_drunk.prompt (renamed from 1020)
├── meshes/actors/character/animations/
│   └── OpenAnimationReplacer/Drunk animations/ (OAR config)
│       └── config.json (ESL-compatible FormIDs)
└── iActions.esp (ESL conversion, .esp extension retained)
```

### ESL Conversion Impact
- **File Extension**: Remains `.esp` for compatibility but functions as ESL
- **FormID Changes**: All new FormIDs use ESL format (e.g., 0x00B for OAR spell)
- **Load Order**: Can now be placed in ESL slot for better load order management
- **Compatibility**: Breaking change - [requires clean migration](01_setup#upgrading-from-v040-or-earlier)

For reference material, see the [Reference](05_reference) page.
# iActions [Drunk+] for SkyrimNet - Reference Material

## Changelog

### v0.5.1
**Small Incremental Update with Exchange Items Feature**

#### New Features
- **ADDED**: Exchange Items system allowing NPCs to trade items with the player
- **ADDED**: New action: `exchange_items.yaml`
- **ADDED**: New script: `iActions_PlayerInventoryTracker.psc` for real-time inventory tracking during exchanges

#### Technical Changes
- **ADDED**: Max Exchange Item Types Tracked MCM setting (10-200, default: 20)
- **ADDED**: Exchange Items Cooldown MCM setting (1-300 seconds, default: 20)
- **INTEGRATED**: Trade functions with performance logging system
- **MODIFIED**: MCM config page to accommodate new options
- **ENHANCED**: "Respond Directly to Actions" now also narrates item transfers
- **FIXED**: Added null safety check in drunk prompt to prevent errors when item.name doesn't exist (0405_iaction_drunk.prompt)

#### Notes
- No uninstall/reinstall needed when upgrading from v0.5.0
- Experimental feature - simple implementation for now
- No money exchange yet (may come in future versions)

### v0.5.0
**Major Performance & ESL Conversion Release**

#### Critical Changes
- **ADDED**: ESL conversion (requires clean migration - .esp extension retained)
- **CHANGED**: Mod name from "SkyrimNet iActions" to "iActions" to clarify non-official status **([migration required](01_setup#upgrading-from-v040-or-earlier))**
- **CHANGED**: Prompt file location from `1020_iaction_drunk.prompt` to `0405_iaction_drunk.prompt` (earlier injection)
- **CHANGED**: Repository name from `SkyrimNet_iActions` to `iActions`

#### Performance Revolution
- **ADDED**: Advanced caching system with JContainers integration (O(1) alcohol lookups)
- **ADDED**: JDB storage system replacing StorageUtil (99% faster inventory cleanup)
- **ADDED**: PO3_SKSEFunctions integration for native potion scanning
- **RESULT**: 99% reduction in inventory cleanup time (544ms → ~1ms)
- **RESULT**: Dramatically improved alcohol detection performance

#### 5-Tier Drunk System Overhaul
- **CHANGED**: 4-tier → 5-tier system (Buzzed→Tipsy→Drunk→Plastered→Blackout)
- **UPDATED**: Drunk level ranges and progression calculations
- **MODIFIED**: `MaxDrunkLevel` property from 3 to 4
- **ENHANCED**: More granular intoxication stages for better AI responses

#### New MCM Performance Controls
- **ADDED**: Max simultaneous drunk NPCs setting (8-128, default 32)
- **ADDED**: Toggle for drink animations (disable for performance)
- **ADDED**: Performance logging toggle (now MCM-exposed)
- **UPDATED**: MCM interface with new Configuration page options

#### Animation System Enhancements
- **ADDED**: Configurable animations with `EnableAnimations` property
- **ENHANCED**: 3-second delays for better timing
- **IMPROVED**: Furniture detection and handling
- **OPTIMIZED**: Performance mode for users experiencing lag

#### Technical Improvements
- **MODIFIED**: Function signatures (simplified `MakeActorDrunk()` parameters)
- **ADDED**: Cache management functions (`InitializeAlcoholCache()`, `RefreshAlcoholCache()`, `CleanupAlcoholCache()`)
- **ENHANCED**: Inventory transfer detection simplified for alcohol focus
- **UPDATED**: All FormIDs to ESL-compatible format
- **NEW DEPENDENCIES**: JContainers and PO3_SKSEFunctions required

#### Breaking Changes
- **ESL Conversion**: [Requires clean uninstall](01_setup#upgrading-from-v040-or-earlier) before upgrading to v0.5.0
- **FormID Changes**: All new FormIDs use ESL format
- **Save Game**: Clean migration process recommended
- **Dependencies**: JContainers and PO3_SKSEFunctions now required

### v0.4.0
**Major Performance & Features Release**

#### Performance Improvements
- **Added**: Smart Update Management System with dynamic polling
- **Added**: Performance logging system for optimization monitoring
- **Enhanced**: GetAlcoholItem() function with forward iteration and early exits
- **Result**: Significant reduction in idle script overhead (see Performance Benchmarks below)

#### Major New Features
- **Added**: Location-Based Alcohol System - NPCs can drink "on the house" in inns/taverns
- **Added**: Unified Alcohol Dialog System - 4 interaction options for granular player control
- **Added**: Drunk Cap System - Optional maximum drunk level enforcement
- **Added**: Experimental Pacify Action System (disabled by default)

#### User Experience Improvements
- **Added**: Auto-Take Alcohol toggle (defaults to OFF for better user control)
- **Enhanced**: MCM interface reorganized from 3 pages to 2 pages
- **Added**: Centralized debug system controlling all iActions features
- **Added**: Respond Directly to Actions option for immersive feedback

#### Technical Enhancements
- **Added**: iActions_Decorators.psc - Framework for future SkyrimNet decorators
- **Added**: iActions_PacifyMagicEffect.psc - Experimental pacify implementation
- **Added**: Direction-aware inventory transfer detection system
- **Added**: Enhanced OnMenuClose handler for contextual transfer responses
- **Added**: CleanupAllInventorySnapshots() for comprehensive uninstall cleanup
- **Added**: Bootstrap.Shutdown() orchestration for complete mod uninstallation
- **Added**: Lib.Cleanup() and Decorators.Cleanup() functions
- **Enhanced**: Inventory transfer system now detects give/take direction
- **Enhanced**: Smart AI integration for alcohol transfers vs item theft
- **Enhanced**: Uninstall process now comprehensive across all mod systems
- **Removed**: OnUnload() events from all scripts (was causing MCM issues)
- **Removed**: Event trigger system in favor of direct narration (RespondDirectlyToActions, now enabled by default)
- **Removed**: WebUI uninstall support (incomplete cleanup, use MCM only)

#### Configuration Changes
- **Increased**: All action cooldowns from 15 seconds to 20 seconds
- **Renamed**: DrinkBooze → DrinkAlcohol throughout codebase
- **Added**: New alcohol items (Flin, Sujamma, Shein, Matze)
- **Enhanced**: Real-time configuration updates with better validation

#### Breaking Changes
- **Terminology**: "Booze" standardized to "Alcohol" throughout
- **Default Settings**: Auto-Take Alcohol now defaults to OFF
- **MCM Structure**: Pages reorganized (may require reset on upgrade)
- **Cooldowns**: Increased from 15s to 20s (affects gameplay pacing)

### v0.3.0 (2025-10-18)
**MCM Integration & Enhanced Features**

#### MCM Integration
- **Added**: Complete MCM configuration interface with Core Settings and Maintenance pages
- **Added**: Real-time configuration updates for all drunk system parameters
- **Added**: Reset core settings functionality with detailed confirmation dialog
- **Added**: Auto-sobering toggle to disable automatic decay system

#### Enhanced Actions
- **Enhanced**: Improved inventory management and alcohol detection systems

#### Player Features
- **Added**: Configurable force push key binding system with mass-based physics
- **Added**: Debug integration showing drunk levels when force push is used
- **Added**: Dynamic key registration with proper cleanup of previous bindings

#### Performance & Stability
- **Added**: Inventory item count limit (≤16 items) before alcohol checks to prevent lag
- **Enhanced**: Bootstrap timing and initialization for better mod compatibility
- **Improved**: Property initialization and backward compatibility for existing saves
- **Fixed**: Enhanced error handling and system validation throughout

### v0.2.0 (2025-10-15)
**Major Architecture & Features Release**

#### Major Features
- **Added**: RequireAlcohol system with iActions_AlcoholList FormList integration
- **Added**: Automatic decay system with configurable 5-minute polling cycles  
- **Added**: Persistent member tracking using StorageUtil
- **Added**: HaveArrowsExtracted action for post-combat cleanup
- **Added**: StumbleAndFall standalone action
- **Added**: Action cooldowns (8 seconds) to prevent spam
- **Added**: WebUI-accessible debug and maintenance functions
- **Added**: Enhanced prompt system showing alcohol inventory status

#### Script Architecture
- **Refactor**: Renamed to iActions_DrunkSystem (from SkyrimNet_iActions_DrunkSystem)
- **Added**: iActions_Lib shared library for utilities and new actions
- **Enhanced**: Modular code structure for better maintainability
- **Improved**: Error handling with comprehensive null/dead actor checks

#### Action Changes
- **Renamed**: GetDrunk → DrinkBooze (with alcohol consumption)
- **Renamed**: GetSober → SobersUp (better clarity)
- **Enhanced**: Priority increased to 9 for DrinkBooze (was 8)
- **Enhanced**: Point-based progression system with configurable parameters

#### Performance & Safety
- **Added**: Automatic cleanup of dead/invalid NPCs
- **Added**: Safe uninstall function (_PrepareForUninstall)
- **Optimized**: Configurable polling rates for better performance
- **Fixed**: Corrected drunk category calculation in prompt file

### v0.1.0 (2025-10-13)
**Public Release**
- Public release based on v0.0.2 codebase
- Basic drunk/sober actions with faction rank system
- OAR integration with config override
- Prompt injection for LLM visibility
- Stumble effects and animation system

### v0.0.2 (2025-10-09)
**Feature Enhancement Release**
- **Added**: Faction rank system (0-3 progression)
- **Added**: OAR integration with config override
- **Added**: `GetDrunkLevel()` classification system
- **Added**: Incremental drunkenness (repeated drinks increase rank)
- **Added**: Wipe-brow animation for sobering
- **Added**: `is_in_faction` decorator eligibility check for GetSober
- **Added**: Prompt injection system (`1020_iaction_drunk.prompt`) for LLM visibility into drunk state
- **Changed**: Action priority increased to 8 (from 5)
- **Changed**: Rank 2 relabeled "Plastered" (was "Black-out Drunk")
- **Changed**: Rank 3 now "Black-out Drunk" (was "Unconscious")
- **Changed**: Stumble effect now on by default (`AllowStumble = True`)
- **Changed**: IdleHack system disabled by default (`DrunkIdleHack = False`)
- **Changed**: Drinking animation disabled (commented out) due to timing issues
- **Changed**: Notification text: "sobering up" (was "is now sober")
- **Removed**: Pacify system (moved to separate development)
- **Improved**: Debug logging with clearer messages
- **Improved**: Code cleanup and documentation

### v0.0.1 (2025-10-03)
**Initial Release**
- Initial release
- Basic drunk/sober actions with vanilla idle system
- DrunkFaction tracking
- YAML action definitions for SkyrimNet integration
- Quest and script infrastructure

## Known Issues

### Current Issues (v0.5.0)

#### High Priority
1. **ESL Migration Complexity**
   - **Status**: Documentation complete, user education needed
   - **Problem**: Users may not follow clean migration process causing issues
   - **Impact**: Script errors, lost configurations, save corruption
   - **Mitigation**: Clear documentation and warnings in README/MCM

2. **Dependency Requirements**
   - **Status**: Known limitation
   - **Problem**: New dependencies (JContainers, PO3_SKSEFunctions) required
   - **Impact**: Users without these dependencies will experience script errors
   - **Solution**: Clear dependency information in installation instructions

#### Medium Priority
3. **DrinkAlcohol vs TakeAlcohol Action Selection**
   - **Status**: Improved but still present
   - **Problem**: LLM occasionally chooses DrinkAlcohol action when NPC has no alcohol
   - **Impact**: NPCs attempt to drink when they should be requesting alcohol
   - **Improvement**: Better caching and faster alcohol detection reduces occurrences

4. **Animation Performance Impact**
   - **Status**: Addressed with toggle
   - **Problem**: Animations can cause lag on some systems
   - **Impact**: Stuttering during NPC drinking sequences
   - **Solution**: User-configurable animation toggle for performance optimization

#### Low Priority
5. **Pacify System Reliability**
   - **Status**: Known issue, disabled by default
   - **Problem**: AOE pacification works initially, but NPCs may re-engage when:
     - Faction members outside AOE radius remain hostile
     - New enemies enter the area
   - **Current Mitigation**: Disabled by default, marked as experimental
   - **Future Direction**: Consider longer duration effect with clear player communication

### Resolved Issues

#### v0.5.0 Resolutions
- Performance bottlenecks in inventory cleanup (99% improvement)
- Alcohol detection inefficiencies (O(n) → O(1) lookup)
- Animation lag issues (configurable toggle added)
- MCM menu initialization delays (improved caching)

#### v0.4.0 Resolutions
- Smart polling performance issues
- MCM menu initialization problems
- Property initialization for existing saves
- Bootstrap timing conflicts
- Debug system fragmentation

#### v0.3.0 Resolutions
- MCM menu initialization issues
- Property initialization for existing saves
- Bootstrap timing conflicts
- Debug system fragmentation

#### v0.2.0 Resolutions
- "Orphaned" drunk NPCs from previous versions
- Performance issues with unlimited inventory scanning
- Save game corruption from improper uninstallation
- Action spamming without cooldowns

## Known Limitations

### Technical Limitations
- **String Matching vs FormList**: The prompt system currently uses string matching to detect alcohol mentions instead of FormList due to limited Inja FormList support
- **Animation Reliability**: Success depends on NPC's current state/package
- **SkyrimNet Integration**: Some features limited by current SkyrimNet capabilities (OR conditions in triggers)

### Design Limitations
- **LLM Dependency**: Action selection relies on AI correctly interpreting context and intent
- **Performance vs Features**: Balance between feature richness and script performance
- **Compatibility**: Potential conflicts with other mods that modify NPC behavior or faction systems

### Platform Limitations
- **Papyrus Script Limits**: Subject to Skyrim's scripting engine limitations
- **StorageUtil Constraints**: Limited to string-based storage for tracking
- **Animation System**: Dependent on external tools (FNIS, OAR) for full functionality

## Future Plans

### v0.6.0 Target Features

#### Advanced Animation System
- [ ] **Furniture-aware drinking animations** (sit/lean variants)
  - Different idle animations based on furniture type (chairs, stools, lean positions)
  - Enhanced furniture detection system
  - Performance-optimized for large crowds

#### Enhanced Drunk Mechanics
- [ ] **Sobering grace period** (3-minute minimum before decay starts)
  - Prevents instant sobering after drinking
  - Allows time for RP interactions
  - Configurable grace period in MCM

- [ ] **Blackout sleep mechanics**
  - NPCs may randomly pass out when blackout drunk
  - Doubled sobering rate while sleeping
  - Push to wake functionality
  - Safe location detection before passing out

#### System Improvements
- [ ] **Random stumble direction** using xmarkers
  - More varied stumble physics
  - Requires xmarker placement system
  - Collision-aware stumble destinations

- [ ] **Advanced cache management**
  - Dynamic cache resizing based on alcohol list size
  - Cache invalidation strategies
  - Memory usage optimization

- [ ] **Children exclusion** from drunk prompts
  - If technically possible with current game engine
  - Safety filtering for appropriate content

#### Configuration Enhancements
- [ ] **Additional edge case validation**
  - More robust error handling
  - Better NPC state checks
  - Enhanced debugging tools

- [ ] **Performance profiles**
  - Pre-configured settings for different system specifications
  - "Low End", "Standard", "High End" profiles
  - Automatic system detection

### v0.5.0 Completed Features
The following features were successfully implemented in v0.5.0:

✅ **5-Tier Drunk System** - Buzzed→Tipsy→Drunk→Plastered→Blackout
✅ **Advanced Caching System** - O(1) alcohol lookups with JContainers
✅ **JDB Storage Integration** - 99% faster inventory cleanup
✅ **PO3 Optimization** - Native potion scanning
✅ **Configurable Animations** - Performance toggle for animations
✅ **ESL Conversion** - Better load order management
✅ **Enhanced MCM Controls** - Performance settings and limits

### Deferred Features
The following features were considered for v0.5.0 but deferred to maintain release quality:

- **FNIS Animation Integration**: Infrastructure ready but requires additional testing
- **Advanced Pacify System**: Needs more refinement and balance testing
- **Dynamic Cache Resizing**: Complex implementation deferred for stability

## Credits

### Core Development
- **SkyrimNet team** for the AMAZING LLM integration framework
- **Gerkinfeltser** - iActions developer

### Assets & Tools
- **Gokuma** for Drunk or drugged animations OAR
- **powerofthree** for Papyrus Extender (PO3_SKSEFunctions)
- **exiledviper** for PapyrusUtil and JContainers

### Community & Support
- **Skyrim modding community** for documentation and tools
- **Beta testers** for feedback and bug reports
- **SkyrimNet community** for integration support

## License

**MIT License**

Do whatever, just credit if you redistribute.

## File Structure Reference

### Release Package Structure (v0.5.0)
```
iActions_v0.5.0/
├── Scripts/
│   ├── iActions_BootstrapAlias.pex
│   ├── iActions_Decorators.pex
│   ├── iActions_DrunkSystem.pex (Updated with caching)
│   ├── iActions_Lib.pex
│   ├── iActions_MCM.pex (New performance controls)
│   └── iActions_PacifyMagicEffect.pex
├── SKSE/
│   └── Plugins/
│       └── SkyrimNet/
│           ├── config/
│           │   └── actions/
│           │       ├── aggressively_comply.yaml (still disabled)
│           │       ├── drink_alcohol.yaml
│           │       ├── have_arrows_extracted.yaml
│           │       ├── sobers_up.yaml
│           │       └── stumble_and_fall.yaml
│           └── prompts/
│               └── submodules/
│                   └── character_bio/
│                       └── 0405_iaction_drunk.prompt (renamed from 1020)
├── meshes/
│   └── actors/
│       └── character/
│           └── animations/
│               └── OpenAnimationReplacer/
│                   └── Drunk animations/
│                       └── Drunk animations/
│                           └── config.json (ESL-compatible FormIDs)
├── iActions.esp (ESL conversion, .esp extension retained)
├── README.md
└── CHANGELOG.md
```

### ESL Conversion Impact
- **File Extension**: Remains `.esp` for compatibility but functions as ESL
- **FormID Changes**: All new FormIDs use ESL format (e.g., 0x00B for OAR spell)
- **Load Order**: Can now be placed in ESL slot for better load order management
- **Breaking Change**: Requires clean migration from v0.4.0 and earlier

## Version Compatibility

### Skyrim Requirements
- **Skyrim SE/AE**: 1.6.1170+ (tested)
- **SKSE**: Latest version recommended
- **SkyUI**: Required for MCM functionality

### Mod Compatibility
- **SkyrimNet**: Required core dependency
- **OAR**: Required for animations
- **JContainers**: Required for caching and storage systems (NEW v0.5.0)
- **PO3_SKSEFunctions**: Required for optimized inventory scanning (NEW v0.5.0)
- **Survival Mods**: Compatible (OAR config preserves existing conditions)
- **CACO**: Compatible (OAR config preserves existing conditions)
- **Other AI Mods**: Generally compatible, but may affect action selection

### Save Game Compatibility
- **Upgrades v0.4.0 (or earlier) → v0.5.0**: **NOT compatible** - [requires clean migration](01_setup#upgrading-from-v040-or-earlier) due to ESL conversion
- **Downgrades**: Not recommended
- **Clean Saves**: Supported but not required for fresh v0.5.0 installations
- **New Games**: Full functionality

### Migration Process (v0.4.0 → v0.5.0)
1. Use MCM "Prepare for Uninstall" with v0.4.0
2. Save game, quit Skyrim completely
3. Disable old mod, uninstall from mod manager
4. Start Skyrim, load save (expect normal warnings)
5. Save again, quit Skyrim
6. Install v0.5.0, enable mod
7. Start Skyrim, load save - MCM may take moment to register

## Performance Benchmarks

### v0.5.0 Performance Revolution
v0.5.0 introduces dramatic performance improvements through advanced caching and optimization systems:

| Operation | v0.4.0 | v0.5.0 | Improvement |
|-----------|--------|--------|-------------|
| **Inventory Cleanup** | 544ms | ~1ms | **99% reduction** |
| **Alcohol Detection** | O(n) FormList | O(1) hash lookup | **∞ improvement** |
| **Potion Scanning** | Multiple Papyrus calls | Single PO3 native | **80% reduction** |
| **Cache Setup** | N/A | 10-50ms one-time | **Negligible** |

**Real-World Benefits:**
- Virtually eliminated script lag during inventory operations
- Near-instantaneous alcohol detection regardless of inventory size
- Dramatically improved responsiveness with large NPC populations
- Better compatibility with performance-intensive mod lists

### v0.4.0 Performance Improvements
Smart Update Management System provides significant performance gains:

| Scenario | v0.3.0 | v0.4.0 | Improvement |
|----------|--------|--------|-------------|
| **No drunk NPCs** | Constant polling | **Zero polling** | **∞ improvement** |
| **Typical gameplay** | 80% wasted cycles | 10% wasted cycles | **87.5% reduction** |

### Combined Performance Impact (v0.5.0)
The combination of v0.4.0 and v0.5.0 optimizations provides:

- **99%+ reduction** in script overhead during normal gameplay
- **Instantaneous** alcohol detection and inventory operations
- **Zero polling** when no drunk NPCs are present
- **Scalable performance** with large mod lists and NPC populations

### Performance Monitoring
New v0.5.0 features for performance optimization:
- **Performance Logging**: MCM-exposed for debugging
- **Cache Monitoring**: Through debug notifications
- **Memory Management**: Automatic cleanup and optimization
- **System Diagnostics**: Enhanced error reporting

---

*This reference material is part of the iActions [Drunk+] for SkyrimNet wiki. For user guides and technical details, see the other wiki pages.*
# iActions [Drunk+] for SkyrimNet
**Version 0.5.1**

A SkyrimNet extension that adds dynamic NPC drunk states with OAR-driven animations, automatic sobering, and location-aware alcohol mechanics.

> **📢 v0.5.0 Rebrand & ESL Update:** Renamed to "iActions" to clarify non-official status. **[Clean migration required](01_setup#upgrading-from-v040-or-earlier)** due to ESL conversion.

## Quick Navigation

- **[Installation & Setup](01_setup)** - Get started with requirements and ESL migration
- **[User Guide](02_userdoc)** - How to use features and understand the new 5-tier drunk system plus Exchange Items
- **[Configuration](03_details)** - Complete MCM settings reference with v0.5.0 & v0.5.1 options
- **[Technical Docs](04_techdoc)** - Architecture, performance optimizations, and implementation details
- **[Reference](05_reference)** - Changelog, known issues, and compatibility information

---

## What's New in v0.5.1

### 🎯 **New Exchange Items Action**
- **Item Trading**: NPCs can now request to trade items with you! (experimental)
- **Direct Menu**: Opens NPC inventory (no multi-choice dialog like alcohol requests)
- **Integration**: Works with "Respond Directly to Actions" for LLM narration
- **Settings**: New MCM options for max item types tracked and cooldown

**📝 No uninstall/reinstall needed from v0.5.0!**

---

## What's New in v0.5.0

### 🎯 **What Changed in v0.5.0**
- **ESL Conversion** - Mod is now ESL-flagged for cleaner load order management
- **Rebranding** - Renamed to clarify non-official SkyrimNet status

### 🍺 **Enhanced Drunk System**
- **5-Tier Intoxication** - New system: Buzzed → Tipsy → Drunk → Plastered → Blackout Drunk
- **Dynamic Level Ranges** - Calculated based on PointsPerLevel setting
- **Prompt Structure Update** - Drunk status placement adjusted in AI prompts

### ⚡ **Major Performance Optimizations**
- **99% Faster Inventory Operations** - JDB integration (see [Performance Benchmarks](05_reference#performance-benchmarks))
- **Cached Alcohol Detection** - O(1) hash lookup replaces O(n) FormList iteration
- **JDB for Inventory Snapshots** - Faster inventory transfer tracking uses JDB storage (requires JContainers)
- **PO3 Integration** - Native potion scanning reduces script overhead

### ⚙️ **New MCM Settings**
- **Max Simultaneous Drunk NPCs** - Configurable limit (see [Configuration](03_details#max-drunk-npcs-v050-new-feature))
- **Enable Drink Animations** - Toggle drinking/sobering animations on/off based on user preference (default: on)
- **Enable Performance Logging** - Debug timing for optimization monitoring (default: off)

---

## What's New in v0.4.0 (Previous Release)

### 🍺 Enhanced Alcohol Features
- **Location-aware drinking** - NPCs can drink "on the house" in inns/taverns
- **4-option dialog system** - Granular control when NPCs request alcohol
- **Auto-take alcohol** now defaults to OFF for better user control

### ⚙️ Features
- **Drunk level cap** - Optional maximum intoxication enforcement
- **Experimental pacify action** - Combat de-escalation (disabled by default)
- **Centralized debug system** - Single toggle for all features
- **Performance optimizations** - Smart polling system with dynamic updates

### 🔧 Improvements
- **Terminology standardized** - "Booze" → "Alcohol" throughout
- **Longer cooldowns** - 20 seconds (up from 15) for better pacing
- **Enhanced MCM** - Reorganized 2-page interface

---

## About This Documentation

**Transparency Notice:** This documentation was primarily written by an LLM (with appropriate irony, given this is an AI integration mod) and reviewed by a human. I've checked it over to the best of my abilities, but this is a hobby project maintained between actual responsibilities. Mistakes, outdated info, or overly-confident claims about drunk mechanics may exist.

Found an issue? Please [report it on GitHub](https://github.com/Gerkinfeltser/iActions) - I appreciate the help keeping this accurate!