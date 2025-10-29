# SkyrimNet iActions - Configuration Details

## MCM Configuration (v0.4.0+)

All settings are easily configurable in-game via the MCM interface with real-time updates - no game restart required.

### MCM Page Structure (v0.4.0)

The MCM interface has been reorganized for better usability:

**Page 1: Drunk Behavior**
- Core drunk system settings
- Alcohol requirements and location-based features
- Auto-sobering and progression controls
- Keybinding configuration

**Page 2: Configuration**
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

- **Disable Alcohol Requirement in Inns** (NEW in v0.4.0)
  - Default: **Disabled**
  - Effect: Waives alcohol requirement when player is in inn/tavern
  - Location detection: Automatic using inn keywords
  - Immersive feature: NPCs can drink "on the house" in taverns

### Auto-Take Alcohol
- **Auto-Take Alcohol** (Updated in v0.4.0)
  - Default: **Disabled** (changed from True in early development)
  - Effect: When enabled, NPCs automatically receive alcohol from player without dialog
  - When disabled: Players see 4-option dialog for each request
  - Recommendation: Keep disabled for better user control

### Drunk Progression
- **Enable Auto-Sobering**
  - Default: **Enabled**
  - Effect: NPCs gradually sober up over time via automatic decay
  - When disabled: NPCs remain drunk until manually sobered
  - Real-time toggle: Starts/stops polling immediately

- **Enable Drunk Level Cap** (NEW in v0.4.0)
  - Default: **Enabled**
  - Effect: Enforces maximum drunk level (prevents unlimited progression)
  - Confirmation dialog: Warns about irreversible reduction when enabling
  - When disabled: Allows unlimited drunk progression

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
- **Enable Debug Notifications** (Updated in v0.4.0)
  - Default: **Disabled**
  - Effect: Shows detailed system information during gameplay
  - Centralized system: Controls debug for all iActions features
  - Uses: Force push drunk levels, rank transitions, setting changes

- **Respond Directly to Actions** (NEW in v0.4.0)
  - Default: **Disabled**
  - Effect: Actions trigger immediate character responses via DirectNarration
  - When enabled: More immersive feedback
  - When disabled: Standard notifications only

### Action Cooldowns
All cooldowns have been increased in v0.4.0 (from 15s to 20s):

- **Drink Alcohol Cooldown**
  - Default: **20 seconds** (Range: 1-30)
  - Effect: Prevents drink spamming by same NPC
  - Updates: Applies immediately to new action attempts

- **Take Alcohol Cooldown** (NEW in v0.4.0)
  - Default: **20 seconds** (Range: 1-30)
  - Effect: Prevents alcohol request spamming
  - Per-NPC: Individual cooldown timers

- **Stumble & Fall Cooldown**
  - Default: **20 seconds** (Range: 1-30)
  - Effect: Prevents stumble spamming by same NPC
  - Applies to: Both drunk and non-drunk stumbling scenarios

- **Pacify Cooldown** (NEW in v0.4.0)
  - Default: **20 seconds** (Range: 1-30)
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

### Backward Compatibility
- **Save Game Support**: New properties initialize cleanly for existing saves
- **Property Migration**: Handles renamed properties gracefully
- **Version Detection**: MCM shows current mod version in footer

### Enhanced Error Handling
- **Null Checks**: Comprehensive validation prevents crashes
- **Property Validation**: Ensures all required properties are available
- **Graceful Degradation**: System continues functioning even if some properties fail

## Script Properties (Creation Kit - Advanced Users)

For mod developers or advanced users who need to modify settings via Creation Kit:

### iActions_DrunkSystem Properties
- `Lib` - Reference to iActions_Lib quest for shared utilities
- `DrunkFaction` - Tracks intoxication state and rank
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
- `EnablePerformanceLogging` - Whether to log performance metrics (default: False)

### iActions_Lib Properties
- `RespondDirectlyToActions` - Whether actions trigger immediate responses (default: False)
- `EnableDebugNotify` - Centralized debug toggle (default: False)
- `PacifySelfSpell` - Self-targeting pacify spell
- `PacifyAOESpell` - AOE pacify spell
- `DrinkAlcoholCooldown` - Cooldown for DrinkAlcohol action (default: 20)
- `TakeAlcoholCooldown` - Cooldown for TakeAlcohol action (default: 20)
- `StumbleAndFallCooldown` - Cooldown for StumbleAndFall action (default: 20)
- `PacifyCooldown` - Cooldown for Pacify actions (default: 20)

### Animation Properties
- `IdleDrunkStart` - Animation for starting drunk state
- `IdleDrunkStop` - Animation for stopping drunk state
- `IdleStop_Loose` - Relaxed idle animation
- `IdleForceDefaultState` - Force default state animation
- `IdleDrink` - Drinking animation
- `IdleWipeBrow` - Wipe brow animation (sobering)
- `IdleGive` - Give/take animation (NEW in v0.4.0)

### Local Properties (Hardcoded)
- `VerboseLogging = True` - Debug traces with `[iAct]` prefix
- `UseFaction = True` - Enable faction-based system
- `AllowStumble = True` - Enable `PushActorAway` visual feedback
- `DrunkIdleHack = False` - Disable legacy idle system

## Action Files Configuration

### Core Actions
- `drink_alcohol.yaml` - Main drinking action (renamed from drink_booze.yaml)
- `sobers_up.yaml` - Sobering action
- `take_alcohol.yaml` - Alcohol request action (NEW in v0.3.0)

### Utility Actions
- `have_arrows_extracted.yaml` - Arrow extraction action
- `stumble_and_fall.yaml` - Stumbling action

### Experimental Actions
- `aggressively_comply.yaml` - Pacify action (DISABLED by default in v0.4.0)

### Action Configuration Structure
Each action file contains:
- `action_name` - Internal name for the action
- `description` - Human-readable description
- `priority` - Action selection priority (higher = more likely to be selected)
- `enabled` - Whether action is available (can be disabled)
- `eligibility_check` - Script and function for determining if action can run
- `execution` - Script and function for action implementation
- `cooldown` - Cooldown time in seconds
- `params` - Parameters passed to execution function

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
- Flin (NEW in v0.4.0)
- Sujamma (NEW in v0.4.0)
- Shein (NEW in v0.4.0)
- Matze (NEW in v0.4.0 - Dragonborn DLC)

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

### Smart Update Management (NEW in v0.4.0)
**Major Performance Improvement: 87.5% reduction in idle script overhead**

The system now uses intelligent polling instead of constant background checks:

**How It Works:**
- **No drunk NPCs?** → Zero polling (no performance impact)
- **Drunk NPCs exist?** → Polling only when needed
- **Startup:** Quick 5-second scan, then switches to smart mode

**Real-World Impact:**
- **Typical gameplay:** 87.5% less script overhead
- **Save files:** Smaller and faster to load
- **Mod compatibility:** Less competition for script resources
- **Large mod lists:** Noticeably better performance

### Inventory Optimization
- **Item Limits**: Alcohol checks only when NPC has ≤16 items
- **Early Exits**: Comprehensive null checks prevent wasted processing
- **Cached Lists**: FormList size cached to avoid repeated calls
- **Forward Iteration**: Better CPU cache performance

## Known Issues (v0.4.0)

### Current Limitations
**Note:** These issues are documented for transparency. Most do not affect core functionality.

#### High Priority Issues
- **DrinkAlcohol vs TakeAlcohol Selection**: NPCs sometimes choose DrinkAlcohol when they have no alcohol
  - **Impact**: NPCs may attempt to drink when they should request alcohol first
  - **Workaround**: Manual alcohol requests still work correctly

#### Medium Priority Issues  
- **TakeAlcohol Eligibility Check**: Not functioning as intended in some cases
  - **Impact**: NPCs may request alcohol when requirement is disabled
  - **Workaround**: System still handles requests properly

- **Pacify System Reliability**: Experimental feature has limitations
  - **Impact**: AOE pacification may not work in all combat scenarios
  - **Note**: Feature is disabled by default for this reason

#### Low Priority Issues
- **Trigger System Limitation**: Requires separate files for different alcohol types
  - **Impact**: Temporary workaround until SkyrimNet adds OR condition support
  - **Note**: Does not affect user experience

### Resolved Issues
- ✅ MCM menu initialization problems (v0.3.0)
- ✅ Performance issues with constant polling (v0.4.0)
- ✅ Debug system fragmentation (v0.4.0)
- ✅ OnUnload() event conflicts (v0.4.0)

## Troubleshooting Configuration

### Common Issues
- **Settings Not Saving**: Ensure MCM is properly initialized
- **Cooldowns Not Working**: Verify SkyrimNet integration is functional
- **Location Detection Not Working**: Check inn keyword assignments
- **Performance Issues**: Increase polling intervals or reduce debug logging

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
