# SkyrimNet iActions - User Documentation

## In This Guide:
1. [How Drinking Works](#how-drinking-works)
2. [Alcohol Provisioning](#alcohol-provisioning)
3. [Enhanced Drunk System](#enhanced-drunk-system)
4. [Additional Actions](#additional-actions)
5. [Player Features](#player-features)
6. [AI Integration Examples](#ai-integration-examples)
7. [Troubleshooting](#troubleshooting)
8. [Important Notes](#important-notes)

---

## How Drinking Works

When NPCs want to drink alcohol, the mod follows this flow:

1. **NPC wants to drink** → AI evaluates if NPC has alcohol in inventory
2. **Has alcohol?** → Triggers **DrinkAlcohol** action (consumes from inventory)
3. **No alcohol?** → Shows **4-option dialog** asking player how to handle the request
4. **Player responds** → Alcohol transferred (or not) based on player choice

This system gives you complete control over when and how NPCs get drunk.

---

## Alcohol Provisioning

When an NPC wants to drink but doesn't have alcohol, a simple message box appears asking how you want to handle it:

**Message:** "Someone is asking you for a drink. How would you like to handle this request?"

**Your Options:**
1. **"Yes, give them a drink"** - Gives them a random drink from your inventory (one time only)
2. **"Yes (Always do this)"** - Gives them a drink AND enables auto-give for all future requests (skip the dialog)
3. **"Let me choose"** - Opens trading menu so you can pick which drink to give
4. **"No, sorry"** - Don't give them anything

**MCM Option:** Toggle "Auto-Take Alcohol" in Configuration page to skip this dialog and always auto-give drinks.

### Inventory Transfer System

When you choose **"Let me choose"**, the mod uses an advanced inventory transfer detection system:

**How it Works:**
```
1. Opens NPC's inventory container menu immediately
2. Takes deferred snapshot of inventory (non-blocking, doesn't lag UI)
3. Waits for you to transfer items or close menu
4. On menu close:
   ├─> FAST PATH: Checks for alcohol transfers first (common case)
   └─> SLOW PATH: Full direction detection if needed
5. Detects what was transferred and in which direction
6. Responds appropriately based on transfer type
```

**Transfer Detection:**
- **Alcohol Priority**: System checks alcohol items first for optimal performance
- **Direction Aware**: Knows if you gave items TO the NPC or took items FROM them
- **Smart Narration**: Reports transfers with context-appropriate messages
- **No Limit on Alcohol**: Scans entire inventory for alcohol (not limited to 16 items)
- **16-Item Limit for Others**: Non-alcohol scans limited to prevent script lag

**What Gets Reported:**
- **Gave Alcohol**: "Player hands NPC [drink name]" → NPC drinks it immediately
- **Gave Non-Alcohol**: "Player gives NPC [item name]" → No drinking occurs
- **Took Item**: "Player takes [item name] from NPC" → LLM is notified
- **No Transfer**: "NPC waits as Player looks through inventory but takes nothing"

**Performance Notes:**
- Snapshot happens AFTER menu opens (prevents UI stutter)
- Uses `WaitMenuMode()` for non-blocking delays
- Alcohol detection prioritized (most common use case)
- Cleanup happens automatically on menu close

**Technical Details (For Modders):**
The system uses a two-phase detection approach:
1. **Fast Path** (`QuickCheckAlcoholTransfer`): Immediately checks if alcohol was added to NPC inventory by comparing against FormList
2. **Slow Path** (`FindTransferredItemWithDirection`): Comprehensive scan that:
   - Compares pre/post inventory snapshots
   - Detects both additions (player gave) and removals (player took)
   - Prioritizes quantity changes for determining primary transfer
   - Falls back to heuristic scoring if no snapshot exists

This approach ensures the common case (giving alcohol) is handled instantly while still supporting complex scenarios like taking items back or giving non-alcohol items.

### What Counts as Alcohol?

The mod uses a **FormList** (`iActions_AlcoholList`) to define valid alcoholic beverages. This list includes common drinks like ale, mead, and wine - specifically chosen because they're **non-unique and non-quest items** to avoid breaking quests or causing conflicts.

**Why a FormList?** It's the most straightforward way to handle alcohol detection in Skyrim's scripting system without needing complex keyword checks or external dependencies.

For the complete list of drinks and how to modify it, see [Configuration Details](03_details.md#formlist-configuration).

---

## Enhanced Drunk System

The drunk system makes NPCs visibly intoxicated with swaying animations based on dialogue context. It uses a faction rank system to track intoxication levels with automatic decay.

**NOTE:** Animations are only applied to "drunk" level and above (new behavior for v0.4.0).

### DrinkAlcohol Action
**Triggers:**
- When NPC drinks alcohol in dialogue
- When dialogue/narration indicates intoxication

**Priority:** 9 (higher priority than most actions - ALWAYS select over GESTURE when alcohol is involved)

**Effect:** 
- Adds NPC to `DrunkFaction` or increments rank (if already drunk)
- Consumes alcohol item from NPC's inventory (if RequireAlcohol enabled)
- Triggers OAR drunk animations based on faction membership (drunk level and above)
- Stumble effect for heavily intoxicated NPCs (black-out drunk level)
- In-game notification showing drunk level and remaining alcohol count
- **Cooldown**: 20 seconds (configurable via MCM)

### Alcohol Inventory System
When `RequireAlcohol` is enabled (default, configurable via MCM), NPCs must have alcohol in their inventory to get drunk:

- **MCM Control**: Toggle "Require Alcohol in Inventory" in Drunk Behavior settings
- **When Enabled** (default): NPCs must have alcohol items to get drunk
- **When Disabled**: NPCs can get drunk without alcohol (like v0.1.0 behavior)
- **Real-time Toggle**: Changes apply immediately to new drink attempts
- **Detection**: Uses `iActions_AlcoholList` FormList to define valid alcohol items (See FormList Configuration in [Configuration Details](03_details.md))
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

**Drunk Cap System:**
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
- Navigate to "Configuration" → "Keybindings"
- Set "Force Push Key" to any desired key
- Key conflicts are detected and warned about
- Can be unbound by setting to "Unbound"

**Debug Integration:**
- When "Enable Debug Notifications" is enabled in MCM, force push displays NPC drunk levels
- Useful for testing and verifying drunk states during gameplay
- Shows rank numbers and drunk categories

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

**Performance**: Minimal impact, safe to leave enabled for regular gameplay

## Enhanced LLM Integration

The mod includes an improved prompt file that **automatically exposes drunk state and alcohol inventory to the LLM**.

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
[Fast path detects alcohol transfer]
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
[Direction detection activates]
[Notification: "Player takes Lockpick from Lyne"]
[LLM is notified of the take action]
*No drinking occurs*
```

### No Transfer:
```
NPC: "Need anything from my pack?"
[Player opens inventory]
[Player browses but doesn't transfer anything]
[Container menu closes]
[Notification: "Lyne waits as Player looks through their inventory but takes nothing"]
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

## Troubleshooting

### Inventory Transfer Issues

**Problem: "NPC doesn't drink after I give them alcohol via inventory"**
- **Cause**: The 16-item scan limit may not have detected the alcohol if NPC has many items
- **Solution**: Use options 1 or 2 in the dialog (auto-give) instead, or give alcohol items earlier in the NPC's inventory order

**Problem: "Transfer detection seems slow or inaccurate"**
- **Cause**: Slow path activated due to complex inventory changes
- **Solution**: This is normal for edge cases. For best results, transfer one item at a time when using "Let me choose"

**Problem: "System detected wrong item as transferred"**
- **Cause**: Heuristic scoring may misidentify if no snapshot exists or multiple items changed
- **Solution**: Alcohol is always checked first, so this typically only affects non-alcohol items. Consider using auto-give for alcohol specifically

**Problem: "Got notification about no transfer when I did transfer something"**
- **Cause**: Item may have been outside the 16-item scan limit (non-alcohol only)
- **Solution**: Alcohol has no scan limit. For other items, ensure they're in the first 16 slots of NPC inventory

### Performance Issues

**Problem: "Game stutters when opening NPC inventory"**
- **Cause**: Large NPC inventories or heavy script load
- **Solution**: 
  - Use "Auto-Take Alcohol" MCM option to bypass inventory menu entirely
  - Remove unnecessary items from NPC inventory
  - Check for script-heavy mods that might compound the issue

**Problem: "Long delay before transfer notification appears"**
- **Cause**: Comprehensive direction detection running on slow path
- **Solution**: Normal for complex transfers. Fast path handles common alcohol transfers instantly

## Important Notes

### Alcohol Requirements
- **Default Behavior**: NPCs need alcohol in their inventory to get drunk
- **Location Override**: Can disable requirement in inns/taverns
- **Manual Control**: Players can choose how to handle alcohol requests
- **Real-time Updates**: All setting changes apply immediately

### Automatic Cleanup
- **Smart Polling**: NPCs gradually sober up every 5 minutes automatically (can be disabled)
- **Performance Optimized**: System only polls when drunk NPCs exist
- **Emergency Functions**: Manual cleanup available via MCM or WebUI

### Cooldown Protection
- **Configurable Cooldowns**: Prevents action spamming (20 seconds default)
- **Per-NPC Tracking**: Each NPC has individual cooldown timers
- **Real-time Updates**: Changes apply immediately

### MCM Integration
- **Complete Configuration**: All settings accessible in-game
- **Immediate Updates**: No game restart required
- **Help Text**: Hover over any option for detailed explanations
- **Maintenance Tools**: Built-in debug and cleanup functions

For configuration details, see the [Configuration Details](03_details.md) page.
