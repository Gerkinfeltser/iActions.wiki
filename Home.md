# iActions [Drunk+] for SkyrimNet

**Version 0.6.5** — NPCs drink, get drunk, sober up, request food, and trade items via SkyrimNet

## What's New in v0.6.5

- **Expanded Alcohol Detection** — 26 vanilla drinks recognized (was 15), including potion-class drinks like Cyrodilic Brandy and Argonian Ale
- **Custom Drinks Config** — Add mod-added alcohol via JSON config without ESP edits
- **Improved Accuracy** — FormID-based detection replaces fragile string-matching
- **Specific Drink Selection** — Tell NPCs "Have a Nord Mead" and they'll look for that exact drink
- **Smart Alcohol Inventory** — New SKSE decorator checks NPC's actual alcohol stock in a single call
- **Helper Agent** — Dedicated SkyrimNet web agent (`iActions Extra Alcohol Helper`) auto-discovers mod-added drinks and generates config — ready to use in the Agents area
- **Prompt Cleanup** — Removed expensive inventory scanning from the drunk prompt
- **Smart Spawning** — Free-drinks mode spawns the specific drink the LLM requested (not random)
- **Exchange Cleanup** — No more pointless narration when nothing is exchanged
- Save-compatible with v0.6.0

## Features

- **5-Tier Drunk System** — Buzzed → Tipsy → Drunk → Plastered → Blackout
- **AI-Driven Drinking** — NPCs request alcohol, consume it, exhibit drunk behavior. Ask for specific drinks by name!
- **Automatic Sobering** — Gradual decay over time, fully configurable
- **Sleep Sobering** — NPCs sober up while you sleep (configurable rate)
- **Receive Food** — Followers request food via dynamic dialog (survival-friendly)
- **Item Exchange** — NPCs can request to trade items with you
- **OAR Animations** — Drunk sway, stumbling, drinking idles
- **Performance Optimized** — 99% faster than legacy versions

## Requirements

- Skyrim SE/AE
- [SkyrimNet](https://www.nexusmods.com/skyrimspecialedition/mods/112587)
- [JContainers SE](https://www.nexusmods.com/skyrimspecialedition/mods/16495)
- [PO3 Papyrus Extender](https://www.nexusmods.com/skyrimspecialedition/mods/22854)
- [Papyrus MessageBox](https://www.nexusmods.com/skyrimspecialedition/mods/83578)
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