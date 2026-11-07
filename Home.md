# iActions [Drunk+] for SkyrimNet

**Version 0.6.8 candidate** — NPCs drink, get drunk, sober up, request food, and trade items via SkyrimNet.

> **[SkyrimNet Beta 25 or newer]([SKYRIMNET_NEXUS_URL]) is REQUIRED. Earlier versions are not supported.**
>
> **Upgrading from v0.6.7 does not require a clean-save migration. Replace the old mod folder rather than merging files.**

## What's New in v0.6.8

- **Skyrim VR support** — One native DLL supports Skyrim SE/AE and VR. The 0.6.8 DLL needs runtime retesting; owner-reported tests for the preceding 0.6.7-numbered VR-capable DLL covered Skyrim 1.6.1170, 1.7.104 and VR 1.4.15. Skyrim 1.5.97, 1.6.640 and 1.7.99 remain untested, expected via Address Library.
- **MessageBox workaround** — Papyrus MessageBox is unavailable on Skyrim VR and 1.7.x; use the MCM auto-take/auto-give workaround for player-supplied drinks and food. See [Setup](Setup#temporary-messagebox-workaround-17x-and-vr).
- **Upgrade installation** — Replace the previous mod folder and enable only one iActions copy; no clean-save migration is required from v0.6.7.
- **SkyrimNet Beta 25 or newer required** — Actions and prompts use the `phospheneoverdrive.iactions` external bundle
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
- **OAR Animations** — Drunk sway, stumbling, drinking idles
- **Optimized Inventory Detection** — Cached alcohol lookups and inventory checks

## Requirements

- Skyrim SE/AE or VR
- SKSE64 or SKSEVR, with Address Library matching your runtime
- **[SkyrimNet Beta 25 or newer]([SKYRIMNET_NEXUS_URL]) — REQUIRED**
- [JContainers SE](https://www.nexusmods.com/skyrimspecialedition/mods/16495) or its VR build
- [PO3 Papyrus Extender](https://www.nexusmods.com/skyrimspecialedition/mods/22854) or Papyrus Extender VR
- [SkyUI SE](https://www.nexusmods.com/skyrimspecialedition/mods/12604) or SkyUI VR
- [Papyrus MessageBox](https://www.nexusmods.com/skyrimspecialedition/mods/83578) for choice dialogs on supported runtimes; unavailable on Skyrim VR and 1.7.x, where the MCM workaround is used instead
- [Open Animation Replacer](https://www.nexusmods.com/skyrimspecialedition/mods/92109) — OPTIONAL
- [Drunk Animations OAR](https://www.nexusmods.com/skyrimspecialedition/mods/62191) — OPTIONAL

## Quick Links

- **[Setup](Setup)** — Installation, upgrading, uninstalling
- **[Guide](Guide)** — Features, MCM settings, troubleshooting, changelog
- **[Nexus Mods]([IACTIONS_NEXUS_URL])** — Primary downloads and future updates
- **[GitHub Releases](https://github.com/Gerkinfeltser/iActions/releases)** — Previous release history; not the primary download source

## About

This mod extends SkyrimNet with drunk-related NPC behaviors. NPCs can drink alcohol, become visibly intoxicated with OAR animations, and gradually sober up over time.

> **Note:** Documentation written by LLM, reviewed by human. Found an issue? [Report it on GitHub](https://github.com/Gerkinfeltser/iActions).

![I'll be here](images/iActions.jpg)