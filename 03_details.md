# SkyrimNet iActions - Configuration Details

## MCM Configuration

All settings are configurable in-game via MCM. Changes apply immediately without restarting.

### MCM Page Structure

The MCM interface has been reorganized for better usability:

**Page 1: Drunk Behavior**
- Core drunk system settings
- Alcohol requirements and location-based features
- Auto-sobering and progression controls
- Drunk level progression settings

**Page 2: Configuration**
- Keybinding configuration
- Maintenance and debug functions
- Advanced settings and performance options
- Cooldown configuration
- System reset options

## Drunk Behavior Page Settings

### Alcohol Requirements
- **Require Alcohol in Inventory**
  - Default: **Enabled**
  - Effect: NPCs must have alcohol items to get drunk
  - When disabled: NPCs can get drunk without alcohol (v0.1.0 behavior)
  - Real-time toggle: Changes apply immediately to new drink attempts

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

### Drunk System Parameters
- **Points Per Level**
  - Default: **2** (Range: 1-10)
  - Effect: Points required for each drunk category
  - Impact: Higher values = slower progression between levels

- **Points Per Drink**
  - Default: **2** (Range: 1-10)
  - Effect: Points added per drink (except first drink)
  - Impact: Higher values = faster intoxication

- **Points Per Decay**
  - Default: **1** (Range: 1-10)
  - Effect: Points reduced per polling cycle
  - Impact: Higher values = faster sobering

- **Member Poll Rate**
  - Default: **300 seconds** (Range: 20-600)
  - Effect: Seconds between drunk member list checks
  - Performance: Lower values = more frequent updates but more overhead

### Keybindings
- **Force Push Key**
  - Default: **Unbound**
  - Effect: Key binding for physics-based object manipulation
  - Configuration: Set to any desired key, conflicts are detected
  - Can be unbound by setting to "Unbound"

## Configuration Page Settings

### Debug Options
- **Enable Debug Notifications**
  - Default: **Disabled**
  - Effect: Shows detailed system information during gameplay
  - Centralized system: Controls debug for all iActions features
  - Uses: Force push drunk levels, rank transitions, setting changes

- **Respond Directly to Actions**
  - Default: **Enabled** (changed in v0.4.0)
  - Effect: When enabled, stumble actions, alcohol acquisition failure messages, alcohol consumption success messages, and area pacify actions send direct narration for immediate character responses via SkyrimNet's DirectNarration system
  - When disabled: Only regular in-game notifications are shown
  - Use case: Direct narration provides more consistent AI responses compared to event triggers
  - Note: If character responses feel spammy, disable this setting to reduce feedback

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

### Maintenance Functions
- **List All Drunk NPCs**
  - Effect: Shows all currently drunk NPCs with their levels
  - Use: Debugging and system monitoring
  - Format: NPC name + rank + drunk category

- **Clear All Drunk NPCs**
  - Effect: Emergency cleanup, removes ALL drunk NPCs immediately
  - Confirmation: Requires user confirmation dialog
  - Use: Emergency situations or testing

- **Scan & Fix Orphaned Drunks**
  - Effect: Finds and fixes NPCs stuck in drunk faction without tracking
  - Use: Repair save corruption issues
  - Automatic: Also runs on game startup

- **Prepare for Uninstall**
  - Effect: Sobers all NPCs and cleans up tracking data
  - Required: Must run before disabling mod
  - Confirmation: Detailed confirmation dialog with warnings

- **Reset Core Settings**
  - Effect: Restores all settings to default values
  - Confirmation: Detailed confirmation dialog showing what will be reset
  - Comprehensive: Resets all MCM options to defaults

## Real-time Configuration Features

### Immediate Updates
- **No Restart Required**: All settings apply immediately without game restart
- **Dynamic Polling**: Auto-sobering toggle starts/stops polling instantly
- **Cooldown Updates**: Changes apply to new action attempts immediately
- **Property Validation**: Enhanced error handling prevents crashes from invalid values

### Backward Compatibility Notes
- **Save Game Support**: New properties initialize cleanly for existing saves in most cases
- **Property Migration**: Handles renamed properties gracefully where possible
- **Version Detection**: MCM shows current mod version in footer
- **Known Issue**: MCM menu issues have been observed when upgrading between versions - use "Prepare for Uninstall" on old version before upgrading, or use WebUI uninstall method if issues occur

### Enhanced Error Handling
- **Null Checks**: Comprehensive validation prevents crashes
- **Property Validation**: Ensures all required properties are available
- **Graceful Degradation**: System continues functioning even if some properties fail

## Script Properties (Creation Kit - Advanced Users)

For mod developers or advanced users who need to modify settings via Creation Kit:

### iActions_DrunkSystem Properties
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
- `MaxDrunkLevel` - Maximum drunk category level (default: 3)
- `EnableDrunkCap` - Whether to enforce maximum drunk level (default: True)
- `EnableAutoTakeAlcohol` - Whether to automatically take alcohol from player (default: False)
- `DisableAlcoholRequirementInInns` - Whether to disable alcohol requirement in inns (default: False)
- `LocTypeInn` - Keyword for inn location detection
- `PlayerIsInInn` - Dynamic property tracking player location
- `EffectiveRequireAlcohol` - Computed property for prompts (location-aware)
- `EnablePerformanceLogging` - Developer-only: Logs function execution times in milliseconds (default: False)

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
- `IdleDrink` - Drinking animation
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
Defines which items count as alcoholic beverages:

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

**FormList Features:**
- Supports potions, food items, or any ingestible with alcohol theme
- Integrated prompt uses basic string matching for AI awareness
- Excludes unique/quest items to prevent conflicts
- Extensible: Add more items via Creation Kit if desired

## Prompt Injection Configuration

### 1020_iaction_drunk.prompt
Located at `SKSE/Plugins/SkyrimNet/prompts/submodules/character_bio/`

**Features:**
- **Automatic Injection**: Adds drunk state information to NPC character bios
- **Context-Aware**: Different descriptions based on render mode
- **Alcohol Status**: Shows inventory status when RequireAlcohol is enabled
- **Location Awareness**: Uses EffectiveRequireAlcohol for simplified logic
- **Inja Templating**: Conditional logic for each rank level

**Template Variables:**
- `{{ drunk_system.EffectiveRequireAlcohol }}` - Location-aware alcohol requirement
- `{{ get_faction_rank(actor, "DrunkFaction") }}` - Current drunk rank
- `{{ render_mode }}` - Context for self-awareness vs observation

## Performance Configuration

### Inventory Optimization
- **Item Limits**: Alcohol checks only when NPC has ≤16 items
- **Early Exits**: Comprehensive null checks prevent wasted processing
- **Cached Lists**: FormList size cached to avoid repeated calls
- **Forward Iteration**: Better CPU cache performance

For detailed performance architecture, see [Technical Documentation](04_techdoc.md).

## Known Issues

### Current Limitations
**Note:** These issues are documented for transparency. Most do not affect core functionality.

- **Pacify System Reliability**: Experimental feature has limitations
  - **Impact**: AOE pacification may not work in all combat scenarios
  - **Note**: Feature is disabled by default for this reason

## Troubleshooting Configuration

### Debug Configuration
- Enable debug notifications to see system operations
- Use "List All Drunk NPCs" to verify tracking
- Check Papyrus logs with `[iAct]` prefix for detailed information
- Use WebUI for advanced debugging functions

### Reset Procedures
- Use "Reset Core Settings" for MCM issues
- Use "Prepare for Uninstall" for save problems
- Use "Clear All Drunk NPCs" for emergency cleanup
- Use "Scan & Fix Orphaned Drunks" for corruption issues

For technical details, see the [Technical Documentation](04_techdoc.md) page.
