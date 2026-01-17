# iActions [Drunk+] for SkyrimNet - Reference Material (v0.5.5)

## Changelog

## What's New in v0.5.5

**Documentation & Maintenance Release**

v0.5.5 is a documentation-focused release that brings wiki content up to date with v0.5.1 features and includes minor internal improvements.

### Documentation Updates
- **Wiki Refresh**: All documentation updated to reflect v0.5.5
- **Exchange Items**: Complete documentation for the item exchange system introduced in v0.5.1
- **Technical Docs**: Added documentation for new scripts (PlayerInventoryTracker, PlayAnimEffect)

### Internal Changes
- **Code Comments**: Added FIXME notes for legacy JIntMap cleanup in DrunkSystem
- **Simplified Cleanup**: Streamlined Cleanup() function in Lib
- **Better Null Checking**: Enhanced validation in exchange processing

### No Breaking Changes
- No new MCM settings
- No new dependencies
- No clean install required from v0.5.1
- Save game compatible with v0.5.1

**Note:** If upgrading from v0.5.0 or earlier, see [v0.5.1 upgrade requirements](#whats-new-in-v051).

## What's New in v0.5.1

### New Exchange Items Action
- **Item Trading**: NPCs can now request to trade items with you! (experimental)
- **Direct Menu**: Opens NPC inventory (no multi-choice dialog like alcohol requests)
- **Integration**: Works with "Respond Directly to Actions" for LLM narration
- **Settings**: New MCM options for max item types tracked and cooldown

**⚠️ Clean install required** - PlayerInventoryAlias changes require fresh install on existing saves. See [Upgrading](01_setup#upgrading).

### v0.5.0
**Major Performance & ESL Conversion Release**

#### Critical Changes
- **ADDED**: ESL conversion (requires clean migration - .esp extension retained)
- **CHANGED**: Mod name from "SkyrimNet iActions" to "iActions" to clarify non-official status **([migration required](01_setup#upgrading))**
- **CHANGED**: Prompt file location from `1020_iaction_drunk.prompt` to `0405_iaction_drunk.prompt` (earlier injection)
- **CHANGED**: Repository name from `SkyrimNet_iActions` to `iActions`

#### Performance Revolution
- **ADDED**: Advanced caching system with JContainers integration (O(1) alcohol lookups)
- **ADDED**: JDB storage system replacing StorageUtil (99% faster inventory cleanup)
- **ADDED**: PO3_SKSEFunctions integration for native potion scanning
- **RESULT**: 99% reduction in inventory cleanup time (544ms → ~1ms)
- **RESULT**: Dramatically improved alcohol detection performance

#### 5-Tier Drunk System Overhaul
- **CHANGED**: 4-tier → 5-tier system (Buzzed→Tipsy→Drunk→Plastered→Blackout)
- **UPDATED**: Drunk level ranges and progression calculations
- **MODIFIED**: `MaxDrunkLevel` property from 3 to 4
- **ENHANCED**: More granular intoxication stages for better AI responses

#### New MCM Performance Controls
- **ADDED**: Max simultaneous drunk NPCs setting (8-128, default 32)
- **ADDED**: Toggle for drink animations (disable for performance)
- **ADDED**: Performance logging toggle (now MCM-exposed)
- **UPDATED**: MCM interface with new Configuration page options

#### Animation System Enhancements
- **ADDED**: Configurable animations with `EnableAnimations` property
- **ENHANCED**: 3-second delays for better timing
- **IMPROVED**: Furniture detection and handling
- **OPTIMIZED**: Performance mode for users experiencing lag

#### Technical Improvements
- **MODIFIED**: Function signatures (simplified `MakeActorDrunk()` parameters)
- **ADDED**: Cache management functions (`InitializeAlcoholCache()`, `RefreshAlcoholCache()`, `CleanupAlcoholCache()`)
- **ENHANCED**: Inventory transfer detection simplified for alcohol focus
- **UPDATED**: All FormIDs to ESL-compatible format
- **NEW DEPENDENCIES**: JContainers and PO3_SKSEFunctions required

#### Breaking Changes
- **ESL Conversion**: [Requires clean uninstall](01_setup#upgrading) before upgrading to v0.5.0
- **FormID Changes**: All new FormIDs use ESL format
- **Save Game**: Clean migration process recommended
- **Dependencies**: JContainers and PO3_SKSEFunctions now required

### v0.4.0
**Major Performance & Features Release**

#### Performance Improvements
- **Added**: Smart Update Management System with dynamic polling
- **Added**: Performance logging system for optimization monitoring
- **Enhanced**: GetAlcoholItem() function with forward iteration and early exits
- **Result**: Significant reduction in idle script overhead (see Performance Benchmarks below)

#### Major New Features
- **Added**: Location-Based Alcohol System - NPCs can drink "on the house" in inns/taverns
- **Added**: Unified Alcohol Dialog System - 4 interaction options for granular player control
- **Added**: Drunk Cap System - Optional maximum drunk level enforcement
- **Added**: Experimental Pacify Action System (disabled by default)

#### User Experience Improvements
- **Added**: Auto-Take Alcohol toggle (defaults to OFF for better user control)
- **Enhanced**: MCM interface reorganized from 3 pages to 2 pages
- **Added**: Centralized debug system controlling all iActions features
- **Added**: Respond Directly to Actions option for immersive feedback

#### Technical Enhancements
- **Added**: iActions_Decorators.psc - Framework for future SkyrimNet decorators
- **Added**: iActions_PacifyMagicEffect.psc - Experimental pacify implementation
- **Added**: Direction-aware inventory transfer detection system
- **Added**: Enhanced OnMenuClose handler for contextual transfer responses
- **Added**: CleanupAllInventorySnapshots() for comprehensive uninstall cleanup
- **Added**: Bootstrap.Shutdown() orchestration for complete mod uninstallation
- **Added**: Lib.Cleanup() and Decorators.Cleanup() functions
- **Enhanced**: Inventory transfer system now detects give/take direction
- **Enhanced**: Smart AI integration for alcohol transfers vs item theft
- **Enhanced**: Uninstall process now comprehensive across all mod systems
- **Removed**: OnUnload() events from all scripts (was causing MCM issues)
- **Removed**: Event trigger system in favor of direct narration (RespondDirectlyToActions, now enabled by default)
- **Removed**: WebUI uninstall support (incomplete cleanup, use MCM only)

#### Configuration Changes
- **Increased**: All action cooldowns from 15 seconds to 20 seconds
- **Renamed**: DrinkBooze → DrinkAlcohol throughout codebase
- **Added**: New alcohol items (Flin, Sujamma, Shein, Matze)
- **Enhanced**: Real-time configuration updates with better validation

#### Breaking Changes
- **Terminology**: "Booze" standardized to "Alcohol" throughout
- **Default Settings**: Auto-Take Alcohol now defaults to OFF
- **MCM Structure**: Pages reorganized (may require reset on upgrade)
- **Cooldowns**: Increased from 15s to 20s (affects gameplay pacing)

### v0.3.0 (2025-10-18)
**MCM Integration & Enhanced Features**

#### MCM Integration
- **Added**: Complete MCM configuration interface with Core Settings and Maintenance pages
- **Added**: Real-time configuration updates for all drunk system parameters
- **Added**: Reset core settings functionality with detailed confirmation dialog
- **Added**: Auto-sobering toggle to disable automatic decay system

#### Enhanced Actions
- **Enhanced**: Improved inventory management and alcohol detection systems

#### Player Features
- **Added**: Configurable force push key binding system with mass-based physics
- **Added**: Debug integration showing drunk levels when force push is used
- **Added**: Dynamic key registration with proper cleanup of previous bindings

#### Performance & Stability
- **Added**: Inventory item count limit (≤16 items) before alcohol checks to prevent lag
- **Enhanced**: Bootstrap timing and initialization for better mod compatibility
- **Improved**: Property initialization and backward compatibility for existing saves
- **Fixed**: Enhanced error handling and system validation throughout

### v0.2.0 (2025-10-15)
**Major Architecture & Features Release**

#### Major Features
- **Added**: RequireAlcohol system with iActions_AlcoholList FormList integration
- **Added**: Automatic decay system with configurable 5-minute polling cycles  
- **Added**: Persistent member tracking using StorageUtil
- **Added**: HaveArrowsExtracted action for post-combat cleanup
- **Added**: StumbleAndFall standalone action
- **Added**: Action cooldowns (8 seconds) to prevent spam
- **Added**: WebUI-accessible debug and maintenance functions
- **Added**: Enhanced prompt system showing alcohol inventory status

#### Script Architecture
- **Refactor**: Renamed to iActions_DrunkSystem (from SkyrimNet_iActions_DrunkSystem)
- **Added**: iActions_Lib shared library for utilities and new actions
- **Enhanced**: Modular code structure for better maintainability
- **Improved**: Error handling with comprehensive null/dead actor checks

#### Action Changes
- **Renamed**: GetDrunk → DrinkBooze (with alcohol consumption)
- **Renamed**: GetSober → SobersUp (better clarity)
- **Enhanced**: Priority increased to 9 for DrinkBooze (was 8)
- **Enhanced**: Point-based progression system with configurable parameters

#### Performance & Safety
- **Added**: Automatic cleanup of dead/invalid NPCs
- **Added**: Safe uninstall function (_PrepareForUninstall)
- **Optimized**: Configurable polling rates for better performance
- **Fixed**: Corrected drunk category calculation in prompt file

### v0.1.0 (2025-10-13)
**Public Release**
- Public release based on v0.0.2 codebase
- Basic drunk/sober actions with faction rank system
- OAR integration with config override
- Prompt injection for LLM visibility
- Stumble effects and animation system

### v0.0.2 (2025-10-09)
**Feature Enhancement Release**
- **Added**: Faction rank system (0-3 progression)
- **Added**: OAR integration with config override
- **Added**: `GetDrunkLevel()` classification system
- **Added**: Incremental drunkenness (repeated drinks increase rank)
- **Added**: Wipe-brow animation for sobering
- **Added**: `is_in_faction` decorator eligibility check for GetSober
- **Added**: Prompt injection system (`1020_iaction_drunk.prompt`) for LLM visibility into drunk state
- **Changed**: Action priority increased to 8 (from 5)
- **Changed**: Rank 2 relabeled "Plastered" (was "Black-out Drunk")
- **Changed**: Rank 3 now "Black-out Drunk" (was "Unconscious")
- **Changed**: Stumble effect now on by default (`AllowStumble = True`)
- **Changed**: IdleHack system disabled by default (`DrunkIdleHack = False`)
- **Changed**: Drinking animation disabled (commented out) due to timing issues
- **Changed**: Notification text: "sobering up" (was "is now sober")
- **Removed**: Pacify system (moved to separate development)
- **Improved**: Debug logging with clearer messages
- **Improved**: Code cleanup and documentation

### v0.0.1 (2025-10-03)
**Initial Release**
- Initial release
- Basic drunk/sober actions with vanilla idle system
- DrunkFaction tracking
- YAML action definitions for SkyrimNet integration
- Quest and script infrastructure

## Known Issues

### Current Issues (v0.5.0)

#### High Priority
1. **ESL Migration Complexity**
   - **Status**: Documentation complete, user education needed
   - **Problem**: Users may not follow clean migration process causing issues
   - **Impact**: Script errors, lost configurations, save corruption
   - **Mitigation**: Clear documentation and warnings in README/MCM

2. **Dependency Requirements**
   - **Status**: Known limitation
   - **Problem**: New dependencies (JContainers, PO3_SKSEFunctions) required
   - **Impact**: Users without these dependencies will experience script errors
   - **Solution**: Clear dependency information in installation instructions

#### Medium Priority
3. **DrinkAlcohol vs TakeAlcohol Action Selection**
   - **Status**: Improved but still present
   - **Problem**: LLM occasionally chooses DrinkAlcohol action when NPC has no alcohol
   - **Impact**: NPCs attempt to drink when they should be requesting alcohol
   - **Improvement**: Better caching and faster alcohol detection reduces occurrences

4. **Animation Performance Impact**
   - **Status**: Addressed with toggle
   - **Problem**: Animations can cause lag on some systems
   - **Impact**: Stuttering during NPC drinking sequences
   - **Solution**: User-configurable animation toggle for performance optimization

#### Low Priority
5. **Pacify System Reliability**
   - **Status**: Known issue, disabled by default
   - **Problem**: AOE pacification works initially, but NPCs may re-engage when:
     - Faction members outside AOE radius remain hostile
     - New enemies enter the area
   - **Current Mitigation**: Disabled by default, marked as experimental
   - **Future Direction**: Consider longer duration effect with clear player communication

### Resolved Issues

#### v0.5.0 Resolutions
- Performance bottlenecks in inventory cleanup (99% improvement)
- Alcohol detection inefficiencies (O(n) → O(1) lookup)
- Animation lag issues (configurable toggle added)
- MCM menu initialization delays (improved caching)

#### v0.4.0 Resolutions
- Smart polling performance issues
- MCM menu initialization problems
- Property initialization for existing saves
- Bootstrap timing conflicts
- Debug system fragmentation

#### v0.3.0 Resolutions
- MCM menu initialization issues
- Property initialization for existing saves
- Bootstrap timing conflicts
- Debug system fragmentation

#### v0.2.0 Resolutions
- "Orphaned" drunk NPCs from previous versions
- Performance issues with unlimited inventory scanning
- Save game corruption from improper uninstallation
- Action spamming without cooldowns

## Known Limitations

### Technical Limitations
- **String Matching vs FormList**: The prompt system currently uses string matching to detect alcohol mentions instead of FormList due to limited Inja FormList support
- **Animation Reliability**: Success depends on NPC's current state/package
- **SkyrimNet Integration**: Some features limited by current SkyrimNet capabilities (OR conditions in triggers)

### Design Limitations
- **LLM Dependency**: Action selection relies on AI correctly interpreting context and intent
- **Performance vs Features**: Balance between feature richness and script performance
- **Compatibility**: Potential conflicts with other mods that modify NPC behavior or faction systems

### Platform Limitations
- **Papyrus Script Limits**: Subject to Skyrim's scripting engine limitations
- **StorageUtil Constraints**: Limited to string-based storage for tracking
- **Animation System**: Dependent on external tools (FNIS, OAR) for full functionality

## Future Plans

### v0.6.0 Target Features

#### Advanced Animation System
- [ ] **Furniture-aware drinking animations** (sit/lean variants)
  - Different idle animations based on furniture type (chairs, stools, lean positions)
  - Enhanced furniture detection system
  - Performance-optimized for large crowds

#### Enhanced Drunk Mechanics
- [ ] **Sobering grace period** (3-minute minimum before decay starts)
  - Prevents instant sobering after drinking
  - Allows time for RP interactions
  - Configurable grace period in MCM

- [ ] **Blackout sleep mechanics**
  - NPCs may randomly pass out when blackout drunk
  - Doubled sobering rate while sleeping
  - Push to wake functionality
  - Safe location detection before passing out

#### System Improvements
- [ ] **Random stumble direction** using xmarkers
  - More varied stumble physics
  - Requires xmarker placement system
  - Collision-aware stumble destinations

- [ ] **Advanced cache management**
  - Dynamic cache resizing based on alcohol list size
  - Cache invalidation strategies
  - Memory usage optimization

- [ ] **Children exclusion** from drunk prompts
  - If technically possible with current game engine
  - Safety filtering for appropriate content

#### Configuration Enhancements
- [ ] **Additional edge case validation**
  - More robust error handling
  - Better NPC state checks
  - Enhanced debugging tools

- [ ] **Performance profiles**
  - Pre-configured settings for different system specifications
  - "Low End", "Standard", "High End" profiles
  - Automatic system detection

### v0.5.0 Completed Features
The following features were successfully implemented in v0.5.0:

✅ **5-Tier Drunk System** - Buzzed→Tipsy→Drunk→Plastered→Blackout
✅ **Advanced Caching System** - O(1) alcohol lookups with JContainers
✅ **JDB Storage Integration** - 99% faster inventory cleanup
✅ **PO3 Optimization** - Native potion scanning
✅ **Configurable Animations** - Performance toggle for animations
✅ **ESL Conversion** - Better load order management
✅ **Enhanced MCM Controls** - Performance settings and limits

### Deferred Features
The following features were considered for v0.5.0 but deferred to maintain release quality:

- **FNIS Animation Integration**: Infrastructure ready but requires additional testing
- **Advanced Pacify System**: Needs more refinement and balance testing
- **Dynamic Cache Resizing**: Complex implementation deferred for stability

## Credits

### Core Development
- **SkyrimNet team** for the AMAZING LLM integration framework
- **Gerkinfeltser** - iActions developer

### Assets & Tools
- **Gokuma** for Drunk or drugged animations OAR
- **powerofthree** for Papyrus Extender (PO3_SKSEFunctions)
- **exiledviper** for PapyrusUtil and JContainers

### Community & Support
- **Skyrim modding community** for documentation and tools
- **Beta testers** for feedback and bug reports
- **SkyrimNet community** for integration support

## License

**MIT License**

Do whatever, just credit if you redistribute.

## File Structure Reference

### Release Package Structure (v0.5.0)
```
iActions_v0.5.0/
├── Scripts/
│   ├── iActions_BootstrapAlias.pex
│   ├── iActions_Decorators.pex
│   ├── iActions_DrunkSystem.pex (Updated with caching)
│   ├── iActions_Lib.pex
│   ├── iActions_MCM.pex (New performance controls)
│   └── iActions_PacifyMagicEffect.pex
├── SKSE/
│   └── Plugins/
│       └── SkyrimNet/
│           ├── config/
│           │   └── actions/
│           │       ├── aggressively_comply.yaml (still disabled)
│           │       ├── drink_alcohol.yaml
│           │       ├── have_arrows_extracted.yaml
│           │       ├── sobers_up.yaml
│           │       └── stumble_and_fall.yaml
│           └── prompts/
│               └── submodules/
│                   └── character_bio/
│                       └── 0405_iaction_drunk.prompt (renamed from 1020)
├── meshes/
│   └── actors/
│       └── character/
│           └── animations/
│               └── OpenAnimationReplacer/
│                   └── Drunk animations/
│                       └── Drunk animations/
│                           └── config.json (ESL-compatible FormIDs)
├── iActions.esp (ESL conversion, .esp extension retained)
├── README.md
└── CHANGELOG.md
```

### ESL Conversion Impact
- **File Extension**: Remains `.esp` for compatibility but functions as ESL
- **FormID Changes**: All new FormIDs use ESL format (e.g., 0x00B for OAR spell)
- **Load Order**: Can now be placed in ESL slot for better load order management
- **Breaking Change**: Requires clean migration from v0.4.0 and earlier

## Version Compatibility

### Skyrim Requirements
- **Skyrim SE/AE**: 1.6.1170+ (tested)
- **SKSE**: Latest version recommended
- **SkyUI**: Required for MCM functionality

### Mod Compatibility
- **SkyrimNet**: Required core dependency
- **OAR**: Required for animations
- **JContainers**: Required for caching and storage systems (NEW v0.5.0)
- **PO3_SKSEFunctions**: Required for optimized inventory scanning (NEW v0.5.0)
- **Survival Mods**: Compatible (OAR config preserves existing conditions)
- **CACO**: Compatible (OAR config preserves existing conditions)
- **Other AI Mods**: Generally compatible, but may affect action selection

### Save Game Compatibility
- **Upgrades v0.4.0 (or earlier) → v0.5.0**: **NOT compatible** - [requires clean migration](01_setup#upgrading) due to ESL conversion
- **Downgrades**: Not recommended
- **Clean Saves**: Supported but not required for fresh v0.5.0 installations
- **New Games**: Full functionality

### Migration Process (v0.4.0 → v0.5.0)
1. Use MCM "Prepare for Uninstall" with v0.4.0
2. Save game, quit Skyrim completely
3. Disable old mod, uninstall from mod manager
4. Start Skyrim, load save (expect normal warnings)
5. Save again, quit Skyrim
6. Install v0.5.0, enable mod
7. Start Skyrim, load save - MCM may take moment to register

## Performance Benchmarks

### v0.5.0 Performance Revolution
v0.5.0 introduces dramatic performance improvements through advanced caching and optimization systems:

| Operation | v0.4.0 | v0.5.0 | Improvement |
|-----------|--------|--------|-------------|
| **Inventory Cleanup** | 544ms | ~1ms | **99% reduction** |
| **Alcohol Detection** | O(n) FormList | O(1) hash lookup | **∞ improvement** |
| **Potion Scanning** | Multiple Papyrus calls | Single PO3 native | **80% reduction** |
| **Cache Setup** | N/A | 10-50ms one-time | **Negligible** |

**Real-World Benefits:**
- Virtually eliminated script lag during inventory operations
- Near-instantaneous alcohol detection regardless of inventory size
- Dramatically improved responsiveness with large NPC populations
- Better compatibility with performance-intensive mod lists

### v0.4.0 Performance Improvements
Smart Update Management System provides significant performance gains:

| Scenario | v0.3.0 | v0.4.0 | Improvement |
|----------|--------|--------|-------------|
| **No drunk NPCs** | Constant polling | **Zero polling** | **∞ improvement** |
| **Typical gameplay** | 80% wasted cycles | 10% wasted cycles | **87.5% reduction** |

### Combined Performance Impact (v0.5.0)
The combination of v0.4.0 and v0.5.0 optimizations provides:

- **99%+ reduction** in script overhead during normal gameplay
- **Instantaneous** alcohol detection and inventory operations
- **Zero polling** when no drunk NPCs are present
- **Scalable performance** with large mod lists and NPC populations

### Performance Monitoring
New v0.5.0 features for performance optimization:
- **Performance Logging**: MCM-exposed for debugging
- **Cache Monitoring**: Through debug notifications
- **Memory Management**: Automatic cleanup and optimization
- **System Diagnostics**: Enhanced error reporting

---

*This reference material is part of the iActions [Drunk+] for SkyrimNet wiki. For user guides and technical details, see the other wiki pages.*
