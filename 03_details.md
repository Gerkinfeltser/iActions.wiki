# iActions - Configuration Details (v0.5.5)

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
  - Effect: When enabled, stumble actions, alcohol acquisition failure messages, alcohol consumption success messages, and area pacify actions send direct narration for immediate character responses via SkyrimNet's DirectNarration system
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
- **v0.5.0 Migration**: ESL conversion requires [clean uninstall process](01_setup#upgrading)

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

### Exchange SkyrimNet Actions (v0.5.1)
- `exchange_items.yaml` - Item exchange/trading action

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

For detailed performance architecture, see [Technical Documentation](04_techdoc.md).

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

For technical details, see the [Technical Documentation](04_techdoc.md) page.
