# SkyrimNet iActions - User Documentation

## Overview

SkyrimNet iActions adds dynamic NPC drunk states with OAR-driven animations, automatic sobering, and additional utility actions. The system integrates with SkyrimNet's AI to create "realistic" drinking scenarios and social interactions.

## Enhanced Drunk System

The drunk system makes NPCs visibly intoxicated with swaying animations based on dialogue context, using a faction rank system to track intoxication levels with automatic decay. **NOTE: These animations are only applied to levels "drunk" & above (new behavior for v0.4.0).**

### DrinkAlcohol Action
**Triggers:**
- When NPC drinks alcohol in dialogue
- When dialogue/narration indicates intoxication

**Priority:** 9 (higher priority than most actions - ALWAYS select over GESTURE when alcohol is involved)

**Effect:** 
- Adds NPC to `DrunkFaction` or increments rank (if already drunk)
- Consumes alcohol item from NPC's inventory (if RequireAlcohol enabled)
- Triggers OAR drunk animations based on faction membership drunk & above
- Stumble effect for heavily intoxicated NPCs (black-out drunk level)
- In-game notification showing drunk level and remaining alcohol count
- **Cooldown**: Configurable cooldown prevents drink spamming (default: 20 seconds in v0.4.0)

### Alcohol Inventory System
When `RequireAlcohol` is enabled (default, configurable via MCM), NPCs must have alcohol in their inventory to get drunk:

- **MCM Control**: Toggle "Require Alcohol in Inventory" in Drunk Behavior settings
- **When Enabled** (default): NPCs must have alcohol items to get drunk
- **When Disabled**: NPCs can get drunk without alcohol (like v0.1.0 behavior)
- **Real-time Toggle**: Changes apply immediately to new drink attempts
- **Detection**: Uses `iActions_AlcoholList` FormList to define valid alcohol items (See [iActions_AlcoholList](03_details#iactions_alcohollist) for the complete list)
- **Consumption**: NPCs equip and "drink" actual alcohol items from their inventory
- **Tracking**: Shows remaining alcohol count in notifications
- **AI Integration**: Prompt system shows alcohol inventory status to help AI understand drinking capability
- **Failure Handling**: If no alcohol found, shows "has no alcohol to drink!" message

### Location-Based Alcohol System (NEW in v0.4.0)
The system now includes location-aware alcohol requirements:

- **Inn/Tavern Detection**: Automatically detects when player is in an inn or tavern
- **Optional Override**: Can disable alcohol requirement in inns via MCM setting
- **Immersive Gameplay**: NPCs can drink "on the house" in taverns when enabled
- **Performance Optimized**: Only checks location when alcohol is required

### Point-Based Drunk Progression System

The system uses configurable point-based progression with automatic decay:

**Configuration Properties (Default Values):**
- `PointsPerLevel = 2` - Points required for each drunk category
- `PointsPerDrink = 2` - Points added per drink (except first drink)
- `PointsPerDecay = 1` - Points reduced per polling cycle
- `MaxDrunkLevel = 3` - Maximum drunk category level
- `MemberPollRate = 300.0` - Polling interval in seconds (5 minutes)

**Drunk Categories:**
| Category | Rank Range Formula | State | Description |
|----------|-------------------|-------|-------------|
| Sober | Not in faction | - | Normal behavior, no animations |
| Tipsy | 0 to (PointsPerLevel-1) | 0 | Light sway animations |
| Drunk | PointsPerLevel to (PointsPerLevel×2-1) | 1 | Moderate sway/stumble |
| Plastered | PointsPerLevel×2 to (PointsPerLevel×3-1) | 2 | Heavy intoxication animations |
| Black-out Drunk | PointsPerLevel×3+ | 3 | Very heavy intoxication with stumbling |

**Example with default PointsPerLevel = 2:**
- Tipsy: 0-1, Drunk: 2-3, Plastered: 4-5, Black-out Drunk: 6+

**Rank Progression Behavior:**
- **First drink**: Joins faction at rank 0 (Tipsy level)
- **Subsequent drinks**: Each drink adds `PointsPerDrink` (2) to current rank
- **Automatic decay**: Every `MemberPollRate` (300 seconds), all drunk NPCs lose `PointsPerDecay` (1) point
- **Complete sobering**: When rank drops below 0, NPC is removed from faction entirely

**Auto-Sobering Control:**
- **Enable Auto-Sobering**: Configurable via MCM Drunk Behavior settings
- **When Enabled** (default): NPCs gradually lose points every polling cycle and eventually sober up
- **When Disabled**: NPCs remain drunk indefinitely until manually sobered via SobersUp action
- **Use Case**: Disable for permanent drunk NPCs or specific roleplay scenarios
- **Real-time Toggle**: Can be changed during gameplay without affecting existing drunk NPCs

**Drunk Cap System (NEW in v0.4.0):**
- **Optional Limit**: Can enable maximum drunk level enforcement
- **MCM Control**: Toggle "Enable Drunk Level Cap" in Drunk Behavior settings
- **Confirmation Dialog**: Warns about irreversible reduction when enabling cap
- **Flexible**: Can disable for unlimited progression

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

## Unified Alcohol Interaction System (NEW in v0.4.0)

The alcohol interaction system has been completely refactored into a unified, intelligent dialog system that gives players granular control over how NPCs acquire drinks.

### TakeAlcohol Action
**Triggers:**
- When NPC wants to drink but has no alcohol in inventory
- When NPCs mention wanting a drink or asking for alcohol
- Social drinking scenarios where NPCs request drinks from others

**Priority:** 8

### The Dialog System

When an NPC requests alcohol, players see this dialog:

**Message:** "Someone is asking you for a drink. How would you like to handle this request?"

**Dialog Options:**
1. **"Yes, give them a drink"** (Index 0)
   - One-time alcohol transfer from player to NPC
   - Auto-selects a valid drink from player inventory
   - Does NOT change future behavior
   - Player retains control per-interaction

2. **"Yes (Always do this)"** (Index 1)  
   - Transfers alcohol immediately
   - **Enables `EnableAutoTakeAlcohol = True`** for all future requests
   - Future interactions skip dialog (instant transfer)
   - Can be disabled later in MCM
   - Persistent preference setting

3. **"Let me choose"** (Index 2)
   - Opens player inventory for manual selection
   - Validates item is actually alcohol
   - Provides feedback for non-alcohol items (with humor)
   - Waits for inventory close, then processes transfer
   - Full player control over which drink

4. **"No, sorry"** (Index 3)
   - Cancels interaction
   - NPC receives nothing
   - Graceful exit with notification

### Intelligent Alcohol Acquisition Flow

```
┌─────────────────────────────────────────┐
│ NPC Requests Alcohol                    │
└────────────────┬────────────────────────┘
                 │
                 ▼
    ┌────────────────────────┐
    │ Is Alcohol Required?   │
    │ (EffectiveRequireAlcohol)│
    └─────┬──────────────┬───┘
          │              │
      YES │              │ NO
          │              │
          ▼              ▼
┌─────────────────┐  ┌──────────────────┐
│ Check Player    │  │ Spawn Random     │
│ Inventory       │  │ Alcohol for NPC  │
└────┬────────────┘  └────┬─────────────┘
     │                    │
     │ Has Alcohol?       │ Success?
     │                    │
     ▼                    ▼
┌─────────────────┐  ┌──────────────────┐
│ Show Dialog     │  │ NPC Drinks       │
│ (4 Options)     │  │ Spawned Alcohol  │
└────┬────────────┘  └──────────────────┘
     │
     ▼
┌─────────────────────────────────┐
│ Process Based on User Choice    │
├─────────────────────────────────┤
│ 0: Transfer once                │
│ 1: Transfer + Enable Auto-Take  │
│ 2: Open Inventory (Manual)      │
│ 3: Cancel                       │
└─────────────────────────────────┘
```

### Edge Case Handling

**Scenario 1: Player Has No Alcohol (Alcohol Required)**
- Dialog never shown, user notified, NPC gets nothing

**Scenario 2: Player Selects Non-Alcohol Item/Non-Valid-Alcohol (Manual Mode)**
- Humorous message, NPC does NOT drink (no valid alcohol)

**Scenario 3: Player Cancels Inventory (Manual Mode)**
- Graceful exit with notification

**Scenario 4: In Inn with Requirement Disabled**
- NPC receives spawned alcohol automatically (no dialog needed)

## Additional Actions

### HaveArrowsExtracted Action
**Triggers:**
- When dialogue indicates arrows/bolts are being removed from a character
- When NPCs mention having projectiles pulled out by themselves or someone else

**Priority:** 8

**Effect:** 
- Removes embedded arrows and crossbow bolts from the character using iActions_Lib.ClearExtraArrows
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
- Uses iActions_Lib.StumbleStandalone_Execute for standalone execution
- **Cooldown**: Configurable cooldown prevents stumble spamming (default: 20 seconds in v0.4.0)

### AggressivelyComply Action (EXPERIMENTAL - v0.4.0)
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

### Force Push System (v0.3.0+)

#### Player Force Push Feature:
**Default Key Binding**: Unbound (configurable via MCM)
**Effect**: 
- Physics-based pushing of objects and NPCs under crosshair
- Mass-based impulse calculations for realistic effects
- Debug integration shows drunk levels when used on NPCs (if debug enabled)

**Configuration via MCM:**
- Navigate to "Drunk Behavior" → "Keybindings"
- Set "Force Push Key" to any desired key
- Key conflicts are detected and warned about
- Can be unbound by setting to "Unbound"

**Debug Integration:**
- When "Enable Debug Notifications" is enabled in MCM, force push displays NPC drunk levels
- Useful for testing and verifying drunk states during gameplay
- Shows rank numbers and drunk categories

## Configurable Action Cooldowns

All major actions have configurable cooldowns via MCM:

**DrinkAlcohol Cooldown:**
- Default: 20 seconds (increased from 8s in v0.3.0)
- Range: 1-300 seconds  
- Prevents drink spamming by same NPC
- Updates SkyrimNet immediately when changed

**Stumble & Fall Cooldown:**
- Default: 20 seconds (increased from 8s in v0.3.0)
- Range: 1-300 seconds
- Prevents stumble spamming by same NPC  
- Updates SkyrimNet immediately when changed

**Real-time Updates**: Cooldown changes apply immediately to new action attempts

## Debug Features

### Enhanced Debug Mode (v0.4.0)
**Purpose**: Display detailed system information during gameplay
**Access**: MCM Configuration → "Enable Debug Notifications"

**When Enabled:**
- Force push on NPCs shows their current drunk rank and category
- Drunk level changes are logged with more detail
- Rank transitions during sobering and decay are visible
- All system operations provide detailed feedback
- Useful for testing, balancing, and verifying mod behavior

**Example Debug Output:**
- "Lyne is drunk (rank 3/6, Plastered level)"
- "Force push on Brynjolf: rank 2/6 (Drunk level)"
- Shows both current rank and maximum possible rank for context

**Performance**: Minimal impact, safe to leave enabled for regular gameplay

## Enhanced LLM Integration

The mod includes an improved prompt file (`SKSE/Plugins/SkyrimNet/prompts/submodules/character_bio/1020_iaction_drunk.prompt`) that **automatically exposes drunk state and alcohol inventory to the LLM**.

**How it works:**
- Uses `get_faction_rank()` decorator to check `DrunkFaction` membership
- If NPC is in the faction (rank 0-3), injects intoxication info into character bio
- When `RequireAlcohol` is enabled, also shows alcohol inventory status
- Provides context-aware descriptions based on `render_mode`:
  - **"full" or "thoughts" mode** (NPC's self-awareness): "You are drunk - noticeably intoxicated with slurred speech and poor balance."
  - **"dialogue_target" mode** (player observation): "Lyne is noticeably drunk - swaying slightly, slurred words, and clearly intoxicated."

**Example injected text:**
```
## Intoxication
Lyne is plastered - heavily drunk, very unsteady, and prone to poor decisions.
Currently carrying alcohol.
```

This allows the AI to naturally incorporate intoxication into:
- Dialogue responses (slurred speech, rambling)
- Decision-making (poor judgment, emotional reactions)
- Self-awareness (acknowledging feeling drunk)
- NPC behavior consistency

## AI Integration Examples

SkyrimNet's AI automatically triggers actions based on conversation context:

### Getting Drunk:
```
Player: "Let's have a drinking contest!"
NPC: "You're on! *chugs ale*"
[AI triggers DrinkAlcohol action]
[Faction rank: 0 → 2]
[Notification: "Lyne drinks. They are now drunk (3 left)"]
[Prompt injection: "Lyne is drunk - noticeably intoxicated..."]
*NPC stumbles and sways visibly*
*NPC's responses become slurred and less inhibited*
```

### Sobering Up:
```
NPC: "My head's clearing up now..."
[AI triggers SobersUp action]
[NPC wipes brow]
[Faction rank: 2 → removed]
[Notification: "Lyne is sobering up"]
[Prompt injection removed]
*NPC returns to normal stance and speech*
```

### Progressive Intoxication:
```
Player: "Another round?"
NPC: "Why not!" *drinks again*
[AI triggers DrinkAlcohol action]
[Faction rank: 2 → 4]
[Notification: "Lyne drinks. They are now plastered (2 left)"]
[Prompt updates: "Lyne is plastered - heavily drunk..."]
*Swaying intensifies*
*NPC makes increasingly poor decisions*
```

### TakeAlcohol (New Dialog System):
```
Player: "Anyone have a drink?"
NPC: "I'd love one, but I'm out! Could you spare some ale?"
[AI triggers TakeAlcohol action]
[Dialog appears: "Someone is asking you for a drink..."]
[Player selects: "Yes, give them a drink"]
[Notification: "Player gives ale to Lyne"]
[Lyne's inventory updated with alcohol]
*NPC can now use DrinkAlcohol action*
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

## Important Notes

### Alcohol Requirements
- **Default Behavior**: NPCs need alcohol in their inventory to get drunk
- **Location Override**: Can disable requirement in inns/taverns
- **Manual Control**: Players can choose how to handle alcohol requests
- **Real-time Updates**: All setting changes apply immediately

### Automatic Cleanup
- **Smart Polling**: NPCs gradually sober up every 5 minutes automatically (can be disabled)
- **Performance Optimized**: System only polls when drunk NPCs exist (87.5% idle overhead reduction)
- **Emergency Functions**: Manual cleanup available via MCM or WebUI

### Cooldown Protection
- **Configurable Cooldowns**: Prevents action spamming (20 seconds default in v0.4.0)
- **Per-NPC Tracking**: Each NPC has individual cooldown timers
- **Real-time Updates**: Changes apply immediately

### MCM Integration
- **Complete Configuration**: All settings accessible in-game
- **Immediate Updates**: No game restart required
- **Help Text**: Hover over any option for detailed explanations
- **Maintenance Tools**: Built-in debug and cleanup functions

For configuration details, see the [Configuration Details](03_details.md) page.
