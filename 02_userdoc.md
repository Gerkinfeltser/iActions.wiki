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

## Additional Actions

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

All major actions have configurable cooldowns via MCM. For complete MCM settings reference, see [Configuration Details](03_details.md).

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

For configuration details, see the [Configuration Details](03_details.md) page.
