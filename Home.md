# iActions [Drunk+] for SkyrimNet
**Version 0.5.5**

A SkyrimNet extension that adds dynamic NPC drunk states with OAR-driven animations, automatic sobering, and location-aware alcohol mechanics.

> **📢 v0.5.5:** Documentation refresh and internal improvements. See [Reference](05_reference#whats-new-in-v055) for details.
> 
> **v0.5.0+ Rebrand & ESL:** Renamed to "iActions" to clarify non-official status. **[Clean migration required](01_setup#upgrading)** from v0.4.x or earlier.

## Quick Navigation

- **[Installation & Setup](01_setup)** - Get started with requirements and ESL migration
- **[User Guide](02_userdoc)** - How to use features and understand the new 5-tier drunk system
- **[Configuration](03_details)** - Complete MCM settings reference with v0.5.5 options
- **[Technical Docs](04_techdoc)** - Architecture, performance optimizations, and implementation details
- **[Reference](05_reference)** - Changelog, known issues, and compatibility information

---

## What's New in v0.5.5

v0.5.5 brings documentation updates and internal improvements. If you're already on v0.5.1, no changes are required.

**Key updates:**
- Complete wiki refresh with v0.5.5 documentation
- Technical documentation for Exchange Items system internals
- Minor internal code improvements

> **Upgrading?** v0.5.5 is save-compatible with v0.5.1. If upgrading from v0.5.0 or earlier, see [Upgrading](01_setup#upgrading) for clean install requirements.

See [Reference](05_reference#whats-new-in-v055) for full changelog.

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

See [Reference](05_reference) for full changelog history including v0.5.0 and earlier releases.

---

## About This Documentation

**Transparency Notice:** This documentation was primarily written by an LLM (with appropriate irony, given this is an AI integration mod) and reviewed by a human. I've checked it over to the best of my abilities, but this is a hobby project maintained between actual responsibilities. Mistakes, outdated info, or overly-confident claims about drunk mechanics may exist.

Found an issue? Please [report it on GitHub](https://github.com/Gerkinfeltser/iActions) - I appreciate the help keeping this accurate!