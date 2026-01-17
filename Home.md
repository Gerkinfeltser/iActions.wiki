# iActions [Drunk+] for SkyrimNet
**Version 0.5.5**

A SkyrimNet extension that adds dynamic NPC drunk states with OAR-driven animations, automatic sobering, and location-aware alcohol mechanics.

> **📢 v0.5.1 Update:** New Exchange Items action for NPC item trading! See [Reference](05_reference#whats-new-in-v051) for details.
> 
> **v0.5.0+ Rebrand & ESL:** Renamed to "iActions" to clarify non-official status. **[Clean migration required](01_setup#upgrading)** from v0.4.x or earlier.

## Quick Navigation

- **[Installation & Setup](01_setup)** - Get started with requirements and ESL migration
- **[User Guide](02_userdoc)** - How to use features and understand the new 5-tier drunk system
- **[Configuration](03_details)** - Complete MCM settings reference with new v0.5.1 options
- **[Technical Docs](04_techdoc)** - Architecture, performance optimizations, and implementation details
- **[Reference](05_reference)** - Changelog, known issues, and compatibility information

---

## What's New in v0.5.1

### 🎯 **New Exchange Items Action**
- **Item Trading**: NPCs can now request to trade items with you! (experimental)
- **Direct Menu**: Opens NPC inventory (no multi-choice dialog like alcohol requests)
- **Integration**: Works with "Respond Directly to Actions" for LLM narration
- **Settings**: New MCM options for max item types tracked and cooldown

**📝 No uninstall/reinstall needed from v0.5.0!**

---

## What's New in v0.5.0

### 🎯 **What Changed in v0.5.0**
- **ESL Conversion** - Mod is now ESL-flagged for cleaner load order management
- **Rebranding** - Renamed to clarify non-official SkyrimNet status

### 🍺 **Enhanced Drunk System**
- **5-Tier Intoxication** - New system: Buzzed → Tipsy → Drunk → Plastered → Blackout Drunk
- **Dynamic Level Ranges** - Calculated based on PointsPerLevel setting
- **Prompt Structure Update** - Drunk status placement adjusted in AI prompts

### ⚡ **Major Performance Optimizations**
- **99% Faster Inventory Operations** - JDB integration (see [Performance Benchmarks](05_reference#performance-benchmarks))
- **Cached Alcohol Detection** - O(1) hash lookup replaces O(n) FormList iteration
- **JDB for Inventory Snapshots** - Faster inventory transfer tracking uses JDB storage (requires JContainers)
- **PO3 Integration** - Native potion scanning reduces script overhead

### ⚙️ **New MCM Settings**
- **Max Simultaneous Drunk NPCs** - Configurable limit (see [Configuration](03_details#max-drunk-npcs-v050-new-feature))
- **Enable Drink Animations** - Toggle drinking/sobering animations on/off based on user preference (default: on)
- **Enable Performance Logging** - Debug timing for optimization monitoring (default: off)

---

## What's New in v0.4.0 (Previous Release)

### 🍺 Enhanced Alcohol Features
- **Location-aware drinking** - NPCs can drink "on the house" in inns/taverns
- **4-option dialog system** - Granular control when NPCs request alcohol
- **Auto-take alcohol** now defaults to OFF for better user control

### ⚙️ Features
- **Drunk level cap** - Optional maximum intoxication enforcement
- **Experimental pacify action** - Combat de-escalation (disabled by default)
- **Centralized debug system** - Single toggle for all features
- **Performance optimizations** - Smart polling system with dynamic updates

### 🔧 Improvements
- **Terminology standardized** - "Booze" → "Alcohol" throughout
- **Longer cooldowns** - 20 seconds (up from 15) for better pacing
- **Enhanced MCM** - Reorganized 2-page interface

---

## About This Documentation

**Transparency Notice:** This documentation was primarily written by an LLM (with appropriate irony, given this is an AI integration mod) and reviewed by a human. I've checked it over to the best of my abilities, but this is a hobby project maintained between actual responsibilities. Mistakes, outdated info, or overly-confident claims about drunk mechanics may exist.

Found an issue? Please [report it on GitHub](https://github.com/Gerkinfeltser/iActions) - I appreciate the help keeping this accurate!