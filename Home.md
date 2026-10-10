# iActions [Drunk+] for SkyrimNet

**Version 0.6.7 (unreleased candidate)** — NPCs drink, get drunk, sober up, request food, and trade items via SkyrimNet. The latest published release remains v0.6.6.

> **SkyrimNet Beta 25 or newer is REQUIRED. Earlier SkyrimNet versions are not supported.**
>
> **Upgrading from v0.6.5 or v0.6.6 does not require MCM uninstall preparation or a clean-save migration. Replace the old mod folder rather than merging files.**

## What's New in v0.6.7

- **Compatibility candidate** — Targets Skyrim 1.5.97, 1.6.640, 1.6.1170, 1.7.99 and 1.7.104; compatibility is still being evaluated. Skyrim VR is not supported.
- **Temporary 1.7.x limitation** — Papyrus MessageBox is not yet rebuilt for 1.7.x. For player-supplied drinks enable MCM **Drunk Behavior → Auto-Take Alcohol**; for food enable **Configuration → Auto-Give Food**. Transfers are automatic, without choice dialogs. Normal NPC-owned drinking does not need auto-take; see [Setup](Setup#temporary-17x-drink-and-food-workaround) for named-drink and reset caveats.
- **SkyrimNet Beta 25 or newer required** — Actions and prompts use the `phospheneoverdrive.iactions` external bundle
- **Canonical action names** — SkyrimNet action identifiers now use snake_case
- **Standalone actions** — Drinking, food requests, arrow extraction and sobering no longer use Food and Drink / Health and Recovery categories
- **Merchant guardrail** — Item exchange is limited to personal handoffs, not merchant transactions
- **Upgrade installation** — Replace the previous mod folder to remove obsolete category files, and enable only one iActions copy

## Features

- **5-Tier Drunk System** — Buzzed → Tipsy → Drunk → Plastered → Blackout
- **AI-Driven Drinking** — NPCs request alcohol, consume it, exhibit drunk behavior. Ask for specific drinks by name!
- **Automatic Sobering** — Gradual decay over time, fully configurable
- **Sleep Sobering** — NPCs sober up while you sleep (configurable rate)
- **Receive Food** — Followers request food via dynamic dialog (survival-friendly)
- **Item Exchange** — NPCs can request to trade items with you
- **OAR Animations** — Drunk sway, stumbling, drinking idles
- **Optimized Inventory Detection** — Cached alcohol lookups and inventory checks

## Requirements

- Skyrim SE/AE
- SKSE and Address Library matching your Skyrim executable
- **[SkyrimNet Beta 25 or newer](https://www.nexusmods.com/skyrimspecialedition/mods/112587) — REQUIRED; earlier versions are not supported**
- [JContainers SE](https://www.nexusmods.com/skyrimspecialedition/mods/16495)
- [PO3 Papyrus Extender](https://www.nexusmods.com/skyrimspecialedition/mods/22854)
- [Papyrus MessageBox](https://www.nexusmods.com/skyrimspecialedition/mods/83578) for choice dialogs; on 1.7.x use the temporary auto-give workaround instead of an incompatible DLL
- [Open Animation Replacer](https://www.nexusmods.com/skyrimspecialedition/mods/92109)
- [Drunk Animations OAR](https://www.nexusmods.com/skyrimspecialedition/mods/62191) (optional but recommended)

## Quick Links

- **[Setup](Setup)** — Installation, upgrading, uninstalling
- **[Guide](Guide)** — Features, MCM settings, troubleshooting, changelog
- **[GitHub Releases](https://github.com/Gerkinfeltser/iActions/releases)**

## About

This mod extends SkyrimNet with drunk-related NPC behaviors. NPCs can drink alcohol, become visibly intoxicated with OAR animations, and gradually sober up over time.

> **Note:** Documentation written by LLM, reviewed by human. Found an issue? [Report it on GitHub](https://github.com/Gerkinfeltser/iActions).

![I'll be here](images/iActions.jpg)