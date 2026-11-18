# User Guide

![Greybeards, red cups](images/greybeards.jpg)

## Features Overview

### Drunk System

NPCs progress through 5 intoxication tiers:

| Level | Description | Behavior |
|-------|-------------|----------|
| **Buzzed** | Just started drinking | Normal animations |
| **Tipsy** | Slight intoxication | Normal animations |
| **Drunk** | Slurred speech, poor balance | Drunk animations (OAR) |
| **Plastered** | Very unsteady | Drunk animations + may stumble |
| **Blackout** | Barely standing | Drunk animations + frequent stumbles |

**How it works** (defaults, configurable in MCM):
- First drink → Buzzed (rank 0)
- Each additional drink → +2 points
- Every 5 minutes → -1 point (auto-sobering)
- When points drop below 0 → NPC sobers completely

### Alcohol Provisioning

**No request prompt:** with neither Magelight UI nor Papyrus MessageBox (on 1.7.104 it needs a community build), enable MCM **Drunk Behavior → Auto-Take Alcohol** before using player-supplied drinks; if greyed out, enable **Require Alcohol in Inventory** first. This transfers a drink automatically without asking you to choose or decline. Normal NPC-owned drinking does not need it, but named-drink requests can check your inventory first. Keep it enabled after resets; the choices below need a request prompt.

When an NPC wants to drink but has no alcohol, a dynamic dialog appears showing the NPC's name:

> **"Lydia is asking for a drink..."**

1. **"Auto Give"** — Give one drink from your inventory
2. **"Always Auto Give"** — Give drink + enable auto-give for future requests
3. **"Give (Choose)"** — Open container menu to select which drink
4. **"Nope"** — Decline

The prompt uses Magelight UI when installed, otherwise `SkyMessage.Show()` (Papyrus MessageBox), and shows the actual NPC name.

**What counts as alcohol:**

The FormList `iActions_AlcoholList` defines recognized drinks:

| Source | Items |
|--------|-------|
| Skyrim.esm | Ale, Alto Wine, Wine, Nord Mead, Black-Briar Mead, Black-Briar Reserve, Honningbrew Mead, Dragon's Breath Mead, Spiced Wine, Argonian Ale, Balmora Blue, Cliff Racer, Cyrodilic Brandy, Stros M'Kai Rum, Velvet LeChance, White-Gold Tower, Colovian Brandy |
| HearthFires.esm | Argonian Bloodwine, Surilie Brothers Wine |
| Dragonborn.esm | Flin, Sujamma, Shein, Mazte, Ashfire Mead |

**Adding custom drinks** — see [Custom Drinks](#custom-drinks) below.

### Where drinks come from

When an NPC drinks, iActions looks for the drink in this order and stops at the first one it finds:

1. **Another NPC (the giver).** When SkyrimNet names an NPC as handing or selling the drink:
   - If the giver carries alcohol, they hand one over.
   - If not, and the giver is a merchant (an innkeeper, for example), the drinker buys one from the giver's shop stock at its base price. A drinker without enough gold doesn't drink, and the narration says why. Buying only happens when alcohol is required.
   - A giver who is dead or too far from the drinker is ignored.
2. **The drinker's own inventory.**
3. **The nearest merchant who sells alcohol.** When no NPC giver was named (or you were named but carry no alcohol), a drinker with nothing buys from the nearest merchant within reach whose stock has alcohol: an innkeeper, a tavern keeper, a general store. Same price and gold check as above; only when alcohol is required. With MCM **Drunk Behavior → NPC Drinks on the House** on (default off), no gold changes hands, here and in step 1, but the narration reads as a normal sale, so neither NPC knows it was free. Your own trades are unchanged.
4. **A free drink**, when alcohol is not required (MCM **Require Alcohol in Inventory** off, or in an inn with **Disable Alcohol Requirement in Inns** on; only locations Skyrim tags as inns count, and some taverns, such as the Drunken Huntsman, are not tagged).
5. **You**, only when SkyrimNet names you as the giver: the request prompt (or Auto-Take) gives a drink from your inventory.

If the NPC asks for a drink by name ("a bottle of Black-Briar Mead"), each step looks for that drink first. The narration says where the drink came from, and the drinker reacts (with a giver or seller, the drinker decides who to address).

### Custom Drinks

**With Keyword Item Distributor (KID):** any item with the keyword `iActions_Alcohol` counts as alcohol. Put lines like these in a text file whose name ends in `_KID.ini` in your Data folder (in MO2, the root of any mod folder), then restart the game:

```ini
; By exact item name or EditorID
Keyword = iActions_Alcohol|Potion|Greenwood Mead,Applewatch Cider

; With Object Categorization Framework (OCF): every drink OCF marks as alcohol
Keyword = iActions_Alcohol|Potion|OCF_AlchDrinkAlcohol
```

With [Object Categorization Framework](https://www.nexusmods.com/skyrimspecialedition/mods/81469), the OCF line is usually all you need. KID writes what it tagged to `po3_KeywordItemDistributor.log` in your SKSE log folder. Drinks found only by keyword count when an NPC or you carry them; they are not used for free spawned drinks (alcohol requirement off).

**Without KID:** you can add mod-added alcoholic beverages (CC content, mod-added drinks) without editing the ESP. Create or edit:

**File**: `SKSE/Plugins/iActions/extra_alcohol.json`

```json
{
  "extra_alcohol": [
    { "plugin": "ccKRTSSE001_AgedFlin.esl", "formID": "0x000C2D", "name": "Aged Flin" },
    { "plugin": "Skyrim.esm", "formID": "0x57A7A", "name": "Double-Distilled Skooma" }
  ]
}
```

#### Field Reference

| Field | Required | Description |
|-------|----------|-------------|
| `plugin` | Yes | Plugin filename (e.g. `Skyrim.esm`, `ccBGSSSE025-Beer.esm`) |
| `formID` | Yes | Hex FormID with `0x` prefix, without load order index |
| `name` | No | Display name for debug logs only |

#### How to Find FormIDs

**Method A — SSEEdit (manual):**
1. Open **SSEEdit** (or xEdit)
2. Load your load order
3. Find the drink item under its plugin
4. Copy the FormID (the hex value before the item name)
5. **Remove the first two digits** (load order index) — keep only the last 6 hex characters
6. Add `0x` prefix — e.g. `xx000C2D` becomes `0x000C2D`

**Method B — SkyrimNet web agent (automatic):**
1. With the game running, open the SkyrimNet Web Dashboard
2. Go to the **Agents** area
3. Select the **iActions Extra Alcohol Helper** agent — it's pre-installed, ready to use
4. It searches the game database, finds mod-added drinks, and outputs the completed JSON — no SSEEdit needed

#### Notes

- The 26 vanilla drinks are already included — no need to add those
- Changes require a **game restart** to take effect
- If a plugin isn't installed, the entry is safely ignored
- Skooma is **not** included by default (it's a drug, not a casual drink) — add it yourself if you want NPCs to drink it

### Specific Drink Selection

You can tell an NPC to drink a specific alcohol by name. For example:

> *"Have a Nord Mead"*
> *"Drink the Alto Wine"*
> *"Try some Sujamma"*

The system searches the player's inventory first, then the NPC's inventory, for a drink matching that name (case-insensitive substring match). If found, that specific drink is used. If not found, the NPC falls back to normal alcohol flow.

**How it works:**
1. LLM passes the drink name as a `drinkName` parameter in the action
2. System searches player inventory for a matching alcohol item
3. If found in player inventory: follows the normal dialog flow (auto-give or dialog choice)
4. If not found in player inventory: checks NPC inventory
5. If not found anywhere: falls back to generic alcohol flow

No MCM setting needed — works automatically when the LLM specifies a drink name.

### Exchange Items

NPCs can request to trade items with you:
- Opens NPC inventory directly
- System tracks what you give/take
- Works with "Respond Directly to Actions" for AI narration

### Sleep Sobering (v0.5.7)

Drunk NPCs gradually sober up while you sleep:

- **How it works**: When you sleep in a bed, all drunk NPCs lose points based on hours slept
- **PointsPerSleepHour MCM Setting**: Controls the sobering rate (0-40, default: 4)
  - Example: 8 hours sleep × 4 points/hour = 32 points lost (~4 drunk tiers)
  - Set to 0 to disable sleep sobering entirely
- **Save-compatible**: Works with existing drunk NPCs from v0.5.5 saves

**Use case**: After a night of heavy drinking at the Bannered Mare, sleep for 8 hours and wake up to find everyone has sobered up significantly.

### Receive Food (v0.6.0)

Followers can request food from the player via dynamic dialog. Designed for survival mode playthroughs where followers otherwise ignore hunger entirely. Restricted to followers only (via action eligibility rules).

**No request prompt:** with neither Magelight UI nor Papyrus MessageBox, enable MCM **Configuration → Auto-Give Food** before using food requests. Food transfers automatically without the choice/decline prompt below, up to **Auto-Give Max Food Items**. Keep the toggle enabled after resets.

> **Note:** Currently tuned for CC Survival Mode. Support for other survival mods may come if there's demand.

**How it works** (enable/disable in MCM or set `enabled` in `receive_food.yaml`):

When a follower asks for food:

1. **"Auto Give"** — Give the best available food item automatically
2. **"Always Auto Give"** — Give food + enable auto-give for future requests
3. **"Give (Choose)"** — Open container menu to pick which food
4. **"Nope"** — Decline

**Food detection** uses `Update.esm` hunger restoration magic effects — the game's own data perfectly separates food from alcohol:

| Effect | What it matches |
|--------|----------------|
| `Survival_FoodRestoreHungerSmall` | Small food (apple, sweetroll, raw meat) |
| `Survival_FoodRestoreHungerMedium` | Medium food (stews, soups) |
| `Survival_FoodRestoreHungerLarge` | Large food (cooked beef, cooked venison) |

This works without CC Survival Mode installed — `Update.esm` ships with all Skyrim SE/AE.

### Additional Actions

- **stumble_and_fall** — NPCs trip and fall (especially when drunk)
- **have_arrows_extracted** — Remove embedded arrows/bolts from characters
- **sobers_up** — NPC clears their head and returns to normal

---

## MCM Settings

### Drunk Behavior Page

| Setting | Default | Effect |
|---------|---------|--------|
| Require Alcohol in Inventory | ON | NPCs need alcohol items to drink |
| Disable Alcohol Requirement in Inns | OFF | Waive the alcohol requirement in locations tagged as inns (not every tavern is) |
| Auto-Take Alcohol | OFF | Skip dialog, auto-give drinks |
| NPC Drinks on the House | OFF | No gold changes hands when an NPC buys a drink, but the narration reads as a normal sale, so neither NPC knows it was free (your trades unchanged) |
| Short-Lived Drink Events | OFF | Drink results stay in scene context for 2 minutes and are never saved to history or memories |
| Enable Auto-Sobering | ON | Gradual point decay over time |
| Enable Drunk Level Cap | ON | Cap progression at Blackout |
| Max Drunk NPCs | 32 | Performance limit (8-128) |
| Points Per Level | 2 | Points per drunk tier |
| Points Per Drink | 2 | Points gained per drink |
| Points Per Decay | 1 | Points lost per poll cycle |
| Poll Rate | 300s | Time between decay checks |
| **PointsPerSleepHour** | **4** | **Points lost per hour of sleep (0-40, 0=disabled)** |

### Configuration Page

| Setting | Default | Effect |
|---------|---------|--------|
| Enable Drink Animations | ON | Play drinking/sobering animations |
| Enable Debug Notifications | OFF | Show detailed system info |
| Respond Directly to Actions | ON | AI narration for actions |
| Enable Performance Logging | OFF | Log timing to Papyrus |
| Drink Cooldown | 20s | Time between drinks per NPC |
| Stumble Cooldown | 20s | Time between stumbles per NPC |
| Exchange Cooldown | 20s | Time between exchange requests |
| Max Exchange Items | 20 | Item types tracked per exchange |
| **Auto-Give Food** | **Off** | **Automatically give food without dialog** |
| **Auto-Give Max Food Items** | **5** | **Max items per food transfer (1-20)** |
| **Food Preference Order** | **L > M > S** | **Which food tier to give first** |
| **Receive Food Cooldown** | **20s** | **Seconds between food requests (1-300s)** |

### Maintenance Functions

- **List All Drunk NPCs** — Show currently drunk NPCs
- **Clear All Drunk NPCs** — Emergency cleanup
- **Scan & Fix Orphaned Drunks** — Fix stuck NPCs
- **Prepare for Uninstall** — Safe cleanup before disabling
- **Reset Core Settings** — Restore defaults

---

## Troubleshooting

### Performance Issues

**Game lags with many drunk NPCs**
- MCM → Drunk Behavior → Reduce "Max Drunk NPCs" to 8-16

### Drunk System Issues

**NPCs stuck at Buzzed with no animations**
- This is intentional — animations start at Drunk level (3rd drink)
- First drink = Buzzed, second = Tipsy, third = Drunk (animations begin)

### General Tips

**Lower-end systems:**
- Disable animations
- Set max drunk NPCs to 8-16
- Enable Auto-Take Alcohol to bypass menus

**High-end systems:**
- All features enabled
- Can increase max drunk NPCs to 64-128

**Found a bug?** [Report issues on GitHub](https://github.com/Gerkinfeltser/SkyrimNet_iActions_dev/issues)

---

## Changelog

### v0.7.0
- **Skyrim VR support** — One native DLL for Skyrim SE/AE and VR (the unpublished 0.6.8 build).
- **Drinks from other NPCs** — NPCs hand each other drinks, merchants sell them, and a drinker with nothing buys from a nearby merchant who sells alcohol; see [Where drinks come from](#where-drinks-come-from).
- **Request prompt** — Drink and food requests use an iActions prompt in [Magelight UI](https://www.nexusmods.com/skyrimspecialedition/mods/193303). It replaces Papyrus MessageBox, which still works where installed (on 1.7.104 with a community build) and is expected to be dropped later.
- **Keyword drinks** — Items with the keyword `iActions_Alcohol` count as alcohol (works with Keyword Item Distributor).
- **New MCM options** — NPC Drinks on the House and Short-Lived Drink Events (Drunk Behavior page, both off by default).
- **Fixes** — Drunk-NPC limit, sobering race, one bottle drunk twice, unusual mod drink names.

### v0.6.7
- **Individual actions** — Drinking, food requests, arrow extraction and sobering are no longer grouped under Food and Drink / Health and Recovery.
- **Upgrading** — Replace the previous iActions mod folder instead of merging files, and enable only one copy.
- **Skyrim versions** — Compatibility work targets selected Skyrim 1.5.x, 1.6.x and 1.7.x versions. See [Setup](Setup) for version requirements and the MCM workaround when no request prompt is installed.
- **Installation layout** — The ZIP has a flat mod root with `iActions.esp`, Scripts, Source, meshes, SKSE and the updated `README-iActions.md`; enable only one iActions copy.


### v0.6.6
- **SkyrimNet requirement** — **SkyrimNet Beta 25 or newer is REQUIRED; earlier versions are not supported**
- **External content bundle** — Actions and prompts now ship under `phospheneoverdrive.iactions`
- **Canonical action names** — All seven SkyrimNet action identifiers now use snake_case
- **Action categories** — Drink/food actions are grouped under `food_and_drink`; arrow extraction/sobering actions are grouped under `health_and_recovery`
- **Merchant guardrail** — `exchange_items` is explicitly limited to personal item handoffs and excluded from merchant transactions
- **Wake-up event ownership** — The wake-up event is no longer included in iActions and is distributed by a separate plugin
- **Safe v0.6.5 upgrade** — Save-compatible normal update; no clean install or uninstall preparation required

### v0.6.5
- **Expanded Alcohol Detection** — 26 vanilla drinks now recognized (was 15), including Argonian Ale, Balmora Blue, Cliff Racer, Cyrodilic Brandy, and more
- **Custom Drinks Config** — Add mod-added alcohol via `SKSE/Plugins/iActions/extra_alcohol.json` without ESP edits
- **SKSE Decorator** — New `iActions_get_npc_alcohol` decorator provides instant NPC alcohol inventory check
- **Smart Spawning** — Free-drinks mode spawns the specific drink requested instead of random
- **Prompt Simplification** — Removed expensive inventory scanning from drunk prompt (now handled by action description)
- **Improved Prompt Accuracy** — Replaced fragile string-matching with proper FormID lookup (fixes "Matze" typo, missed drinks)
- **Exchange Cleanup** — Empty exchanges no longer trigger pointless AI narration
- **Specific Drink Selection** — NPCs can request specific drinks by name (e.g. "Have a Nord Mead")
- Save-compatible with v0.6.0

### v0.6.0
- **Receive Food Action** — Followers request food via dynamic dialog
- **Food Tier Priority** — Configurable Large/Medium/Small preference ordering
- **Papyrus MessageBox** — New dependency for dynamic NPC-name dialogs
- **Drink Dialog Migration** — Alcohol dialog now uses SkyMessage.Show() with NPC names
- New MCM settings: Auto-Give Food, Max Food Items, Food Preference Order, Receive Food Cooldown
- Save-compatible with v0.5.7

### v0.5.7
- **Sleep Sobering** — Drunk NPCs sober up while you sleep
- **PointsPerSleepHour MCM Setting** — Configure sleep sobering rate (0-40, default: 4)
- Save-compatible with v0.5.5

### v0.5.5
- Documentation refresh for v0.5.1 features
- Technical docs for new scripts
- Minor internal improvements
- Save-compatible with v0.5.1

### v0.5.1
- **Exchange Items** — NPCs can trade items
- New MCM settings for exchange limits/cooldown
- Clean install required from v0.5.0

### v0.5.0
- **5-Tier Drunk System** — Buzzed → Tipsy → Drunk → Plastered → Blackout
- **ESL Conversion** — Better load order management
- **99% Faster** — JDB storage, O(1) alcohol lookups, PO3 integration
- **New MCM Controls** — Max drunk NPCs, animation toggle, performance logging
- **Rebranded** — Clarified non-official SkyrimNet status
- Clean install required from v0.4.x

### v0.4.0
- Smart polling (zero overhead when no drunk NPCs)
- Location-based alcohol (waive requirement in inns)
- 4-option alcohol dialog
- Drunk cap system
- Increased cooldowns to 20s
- MCM reorganized to 2 pages

### v0.3.0
- MCM integration
- Force push keybind
- Auto-sobering toggle
- Debug system

### v0.2.0
- Require alcohol system
- Automatic decay
- Arrow extraction action
- Stumble action

### v0.1.0
- Initial release
- Basic drunk/sober actions
- OAR integration
- Prompt injection

---

For installation help, see **[Setup](Setup)**.
