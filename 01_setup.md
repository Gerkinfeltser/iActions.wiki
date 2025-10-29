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
3. Review settings in both "Drunk Behavior" and "Configuration" pages
4. Adjust settings to your preference (all changes apply immediately)

## Safe Uninstallation

⚠️ **IMPORTANT**: This mod uses StorageUtil to track drunk NPCs across your save. **"Save corruption" refers to NPCs remaining stuck in the drunk faction without proper tracking** - they won't automatically sober up and may stay permanently drunk.

### For v0.3.0+ users (Recommended - MCM Method):
1. Open MCM menu in-game
2. Navigate to "SkyrimNet iActions [Drunk+]" → "Configuration" page
3. Click "Prepare for Uninstall" → Confirm with "Yes"
4. Wait for confirmation: "Uninstall preparation complete. Save your game, then disable the mod."
5. Save your game
6. Disable `SkyrimNet_iActions.esp` in your mod manager

### Alternative (WebUI Method):
1. Open SkyrimNet's WebUI **Game Data Explorer** interface
2. Click the **📜 Quests** button
3. Find **"iActions for SkyrimNet (Drunk & Misc)"** and click the **🔍 View Scripts** button
4. Click the **"iActions_DrunkSystem"** entry to expand it
5. Find **"_PrepareForUninstall"** and click the green **"Execute Function"** button
6. Refocus Skyrim and wait for confirmation: **"iActions: Uninstall cleanup complete. Safe to disable mod."**
7. Save your game
8. Disable `SkyrimNet_iActions.esp` in your mod manager

### For users upgrading from v0.1.0 or earlier:
The OnInit function automatically scans for and fixes "orphaned" drunk NPCs from previous versions, adding them back to the tracking system. No manual intervention needed.

**Do not skip the uninstall steps** or drunk NPCs may remain permanently stuck in drunk animations without the ability to naturally sober up.

## Debug Functions

### MCM Access (Easier Method)
Access via MCM → "SkyrimNet iActions [Drunk+]" → "Configuration" page:
- **List All Drunk NPCs** - Shows all currently drunk NPCs with their levels
- **Clear All Drunk NPCs** - Emergency cleanup, removes ALL drunk NPCs immediately (requires confirmation)
- **Scan & Fix Orphaned Drunks** - Finds and fixes NPCs stuck in drunk faction

### WebUI Access (Alternative Method)
You can also use the WebUI to call these functions for debugging:
- **_ListDrunkMembersNotify** - Shows all currently drunk NPCs with their levels
- **_ClearAllDrunkMembersNotify** - Emergency cleanup, removes ALL drunk NPCs immediately
- **_ScanAndFixOrphanedDrunksNotify** - Finds and fixes NPCs stuck in drunk faction

## v0.4.0 Migration Notes

### Major Performance Improvement
**87.5% reduction in idle script overhead** - v0.4.0 includes revolutionary performance optimizations that dramatically reduce script lag during normal gameplay.

### MCM Menu Changes
The MCM interface has been reorganized from 3 pages to 2 pages:
- **v0.3.0**: Core Settings, Advanced Settings, Maintenance
- **v0.4.0**: Drunk Behavior, Configuration (includes maintenance functions)

If you experience MCM menu issues after upgrading:
1. Use the "Prepare for Uninstall" function in v0.3.0 before upgrading
2. Or use the WebUI uninstall method
3. Install v0.4.0 on a clean save

### Default Setting Changes
- **Auto-Take Alcohol**: Now defaults to **OFF** (was ON in earlier v0.4.0 development)
- **Cooldowns**: Increased from 15 seconds to 20 seconds for all major actions
- **Terminology**: "Booze" changed to "Alcohol" throughout the interface

## Troubleshooting

### Common Installation Issues
- **MCM menu not appearing**: Ensure SkyUI is properly installed and MCM is working
- **Animations not playing**: Verify OAR and drunk animation mod are installed and loaded before SkyrimNet_iActions
- **Load order issues**: Double-check that SkyrimNet_iActions.esp is AFTER the drunk animation mod

### Performance Issues
- **Lag during alcohol checks**: The system limits inventory checks to NPCs with ≤16 items to prevent performance issues
- **Script overhead**: v0.4.0 includes major performance optimizations (87.5% reduction in idle overhead)

### Save Game Issues
- **"Orphaned" drunk NPCs**: Use the "Scan & Fix Orphaned Drunks" function
- **Upgrade problems**: Use the uninstall procedure before upgrading versions

For additional troubleshooting, see the [Reference](05_reference.md) page for known issues and solutions.
