# iActions [Drunk+] for SkyrimNet

**Version 0.7.0** — NPCs drink, get drunk, sober up, request food, and trade items via SkyrimNet.

> **[SkyrimNet](https://www.nexusmods.com/skyrimspecialedition/mods/198346) is REQUIRED.**
>
> **Upgrading from v0.6.7 does not require a clean-save migration. Replace the old mod folder rather than merging files.**

## What's New in v0.6.8

- **Skyrim VR support** — One native DLL supports Skyrim SE/AE and VR. 0.7.0 was tested on Skyrim 1.6.1170 and 1.7.104; VR 1.4.15 was tested with the 0.6.8 build; 0.7.0 is untested on VR. Expected to work on 1.5.97, 1.6.640 and 1.7.99 via Address Library, but untested.
- **Request prompt** — Drink and food requests ask you through Magelight UI, which replaces Papyrus MessageBox (on 1.7.104 it needs a community build; expected to be dropped later). With neither, use the MCM workaround. See [Setup](Setup#no-request-prompt-mcm-workaround).
- **Upgrade installation** — Replace the previous mod folder and enable only one iActions copy; no clean-save migration is required from v0.6.7.
- **SkyrimNet required** — Actions and prompts use the `phospheneoverdrive.iactions` external bundle
- **Canonical action names** — SkyrimNet action identifiers use snake_case
- **Standalone actions** — Drinking, food requests, arrow extraction and sobering no longer use Food and Drink / Health and Recovery categories
- **Merchant guardrail** — Item exchange is limited to personal handoffs, not merchant transactions

## Features

- **5-Tier Drunk System** — Buzzed → Tipsy → Drunk → Plastered → Blackout
- **AI-Driven Drinking** — NPCs request alcohol, consume it, exhibit drunk behavior. Ask for specific drinks by name!
- **Automatic Sobering** — Gradual decay over time, fully configurable
- **Sleep Sobering** — NPCs sober up while you sleep (configurable rate)
- **Receive Food** — Followers request food via dynamic dialog (survival-friendly)
- **Item Exchange** — NPCs can request to trade items with you
- **OAR Animations** — Drunk sway, stumbling and drinking idles via the included OAR configuration, adapted from samuelga24's Drunk or drugged animations OAR
- **Optimized Inventory Detection** — Cached alcohol lookups and inventory checks

## Requirements

- Skyrim SE/AE or VR
- SKSE64 or SKSEVR, with Address Library matching your runtime
- **[SkyrimNet](https://www.nexusmods.com/skyrimspecialedition/mods/198346) — REQUIRED**
- [JContainers SE](https://www.nexusmods.com/skyrimspecialedition/mods/16495) or its VR build
- [PO3 Papyrus Extender](https://www.nexusmods.com/skyrimspecialedition/mods/22854) or Papyrus Extender VR
- [SkyUI SE](https://www.nexusmods.com/skyrimspecialedition/mods/12604) or SkyUI VR
- [PapyrusUtil SE](https://www.nexusmods.com/skyrimspecialedition/mods/13048) or its VR build
- For request prompts, [Magelight UI](https://www.nexusmods.com/skyrimspecialedition/mods/193303) (recommended) or [Papyrus MessageBox](https://www.nexusmods.com/skyrimspecialedition/mods/83578) (on 1.7.104 it needs a community build); with neither, the MCM workaround applies
- [Keyword Item Distributor](https://www.nexusmods.com/skyrimspecialedition/mods/55728) — OPTIONAL, to tag mod drinks
- [Open Animation Replacer](https://www.nexusmods.com/skyrimspecialedition/mods/92109) — OPTIONAL
- Optional separate animation download: [Drunk or drugged animations OAR](https://www.nexusmods.com/skyrimspecialedition/mods/62191) by samuelga24 (assets not included)

## Quick Links

- **[Setup](Setup)** — Installation, upgrading, uninstalling
- **[Guide](Guide)** — Features, MCM settings, troubleshooting, changelog
- **[Nexus Mods]([IACTIONS_NEXUS_URL])** — Primary downloads and future updates
- **[GitHub Releases](https://github.com/Gerkinfeltser/iActions/releases)** — Previous release history; not the primary download source

## About

This mod extends SkyrimNet with drunk-related NPC behaviors. NPCs can drink alcohol, become visibly intoxicated with OAR animations, and gradually sober up over time.

**Made with AI.** iActions couldn't have been made without the aid of AI, but it is tested by real humans.

> **Note:** Documentation written by LLM, reviewed by human. Found an issue? [Report it on GitHub](https://github.com/Gerkinfeltser/iActions).

![I'll be here](images/iActions.jpg)