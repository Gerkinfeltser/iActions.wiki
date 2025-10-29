# SkyrimNet iActions - Reference Material

## Changelog

### v0.4.0 (Upcoming - Development)
**Major Performance & Features Release**

#### Performance Breakthrough
- **Added**: Smart Update Management System - **87.5% reduction in idle script overhead**
- **Added**: Dynamic polling that stops completely when no drunk NPCs exist
- **Added**: Performance logging system for optimization monitoring
- **Enhanced**: GetAlcoholItem() function with forward iteration and early exits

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
- **Removed**: OnUnload() events from all scripts (was causing MCM issues)
- **Removed**: Short-term events system (simplified architecture)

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

#### Known Issues
- DrinkAlcohol vs TakeAlcohol action selection needs refinement
- TakeAlcohol eligibility check not fully working as intended
- Pacify system has reliability limitations (experimental)
- Trigger system limited by SkyrimNet AND condition support

### v0.3.0 (2025-10-18)
**MCM Integration & Enhanced Features**

#### MCM Integration
- **Added**: Complete MCM configuration interface with Core Settings and Maintenance pages
- **Added**: Real-time configuration updates for all drunk system parameters
- **Added**: Reset core settings functionality with detailed confirmation dialog
- **Added**: Auto-sobering toggle to disable automatic decay system

#### Enhanced Actions
- **Added**: TakeAlcohol action for NPCs to request alcohol from player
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

### Current Issues (v0.4.0)

#### High Priority
1. **DrinkAlcohol vs TakeAlcohol Action Selection**
   - **Status**: Being actively worked on
   - **Problem**: LLM frequently chooses DrinkAlcohol action even when NPC has no alcohol
   - **Impact**: NPCs attempt to drink when they should be requesting alcohol
   - **Potential Solutions**: Merge TakeAlcohol functionality into DrinkAlcohol, improve action descriptions/priorities

2. **TakeAlcohol Eligibility Check**
   - **Status**: Not functioning as intended
   - **Problem**: `TakeAlcohol_IsEligible()` doesn't consistently prevent unnecessary requests
   - **Impact**: NPCs may request alcohol when alcohol requirement is disabled
   - **Investigation**: Requires deeper SkyrimNet integration testing

#### Medium Priority
3. **Pacify System Reliability**
   - **Status**: Known issue, disabled by default
   - **Problem**: AOE pacification works initially, but NPCs may re-engage when:
     - Faction members outside AOE radius remain hostile
     - New enemies enter the area
   - **Current Mitigation**: Disabled by default, marked as experimental
   - **Future Direction**: Consider longer duration effect with clear player communication

#### Low Priority
4. **Trigger System Workaround**
   - **Status**: Temporary workaround in place
   - **Problem**: SkyrimNet only supports AND conditions, not OR
   - **Impact**: Requires 3 separate trigger files for alcohol types
   - **Future**: Consolidate when SkyrimNet adds OR support

### Resolved Issues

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

## Future Plans

### v0.5.0 Target Features

#### Animation System Completion
- [ ] **Furniture-aware drinking animations** (sit/lean variants)
  - Different idle animations based on furniture type (chairs, stools, lean positions)
  - Requires additional animation work
  - Infrastructure already in place and tested

#### Enhanced Drunk Mechanics
- [ ] **Sobering grace period** (3-minute minimum before decay starts)
  - Prevents instant sobering after drinking
  - Allows time for RP interactions

- [ ] **Enhanced drunk tier system** (6 levels total)
  - New progression: Sober → Buzzed → Tipsy → Drunk → Plastered → Blackout → Unconscious
  - More granular intoxication stages

- [ ] **Blackout sleep mechanics**
  - NPCs may randomly pass out when blackout drunk
  - Doubled sobering rate while sleeping
  - Push to wake functionality

#### System Improvements
- [ ] **Random stumble direction** using xmarkers
  - More varied stumble physics
  - Requires xmarker placement system

- [ ] **Children exclusion** from drunk prompts
  - If technically possible with current game engine

#### Configuration Enhancements
- [ ] **Configurable animation timing**
  - MCM options for animation duration
  - Customizable wait times

- [ ] **Additional edge case validation**
  - More robust error handling
  - Better NPC state checks

- [ ] **Drunk member count limits**
  - Performance safeguard for large NPC populations

### Later Development (v0.6.0+)

#### Advanced Features
- [ ] **Dynamic NPC relationships** affected by drinking behavior
- [ ] **Location-specific drunk behaviors** (different behaviors in different venue types)
- [ ] **Weather/Time-based drinking patterns**
- [ ] **Economic system integration** (cost of drinks, barkeep interactions)

#### Performance & Compatibility
- [ ] **Multiplayer compatibility** (if SkyrimNet adds support)
- [ ] **Enhanced mod compatibility** patches
- [ ] **Advanced performance monitoring** tools

#### Infrastructure (Already Complete)
✅ Event triggers directory structure (may use in v0.4.0 or later)  
✅ Animation system infrastructure (FNIS integration confirmed working)  
✅ Decorator framework (ready for future data providers)  
✅ Pacify system foundation (experimental, needs refinement)

### Deferred Features
The following features were considered for v0.4.0 but deferred to maintain release quality:

- **Animation System**: Infrastructure complete but deferred to v0.5.0 for polish
- **Trigger System**: Temporary workaround in place, awaiting SkyrimNet OR condition support
- **Advanced Pacify**: Needs more testing and refinement

## Current Limitations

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

## Credits

### Core Development
- **SkyrimNet team** for the LLM integration framework
- **Gerkinfeltser** - SkyrimNet iActions developer

### Assets & Tools
- **Gokuma** for Drunk or drugged animations OAR
- **powerofthree** for Papyrus Extender
- **exiledviper** for PapyrusUtil

### Community & Support
- **Skyrim modding community** for documentation and tools
- **Beta testers** for feedback and bug reports
- **SkyrimNet community** for integration support

## License

**MIT License**

Do whatever, just credit if you redistribute.

### Summary
- ✅ Commercial use allowed
- ✅ Modification allowed
- ✅ Distribution allowed
- ✅ Private use allowed
- ⚠️ Must include copyright and license notice
- ⚠️ Must credit original authors

## File Structure Reference

### Release Package Structure
```
SkyrimNet_iActions_v0.4.0/
├── Scripts/
│   ├── iActions_BootstrapAlias.pex
│   ├── iActions_Decorators.pex
│   ├── iActions_DrunkSystem.pex
│   ├── iActions_Lib.pex
│   ├── iActions_MCM.pex
│   └── iActions_PacifyMagicEffect.pex
├── SKSE/
│   └── Plugins/
│       └── SkyrimNet/
│           ├── config/
│           │   └── actions/
│           │       ├── aggressively_comply.yaml
│           │       ├── drink_alcohol.yaml
│           │       ├── have_arrows_extracted.yaml
│           │       ├── sobers_up.yaml
│           │       ├── stumble_and_fall.yaml
│           │       └── take_alcohol.yaml
│           └── prompts/
│               └── submodules/
│                   └── character_bio/
│                       └── 1020_iaction_drunk.prompt
├── meshes/
│   └── actors/
│       └── character/
│           └── animations/
│               └── OpenAnimationReplacer/
│                   └── Drunk animations/
│                       └── Drunk animations/
│                           └── config.json
├── SkyrimNet_iActions.esp
├── README.md
└── CHANGELOG.md
```

### Development Structure
```
SkyrimNet_iActions_dev/
├── Source/
│   └── Scripts/
│       ├── iActions_BootstrapAlias.psc
│       ├── iActions_Decorators.psc
│       ├── iActions_DrunkSystem.psc
│       ├── iActions_Lib.psc
│       ├── iActions_MCM.psc
│       └── iActions_PacifyMagicEffect.psc
├── _build_tools/
├── _docs/
├── _releases/
│   └── SkyrimNet_iActions_wiki/
│       ├── 01_setup.md
│       ├── 02_userdoc.md
│       ├── 03_details.md
│       ├── 04_techdoc.md
│       └── 05_reference.md
├── meshes/
├── Scripts/
├── SKSE/
└── SkyrimNet_iActions.esp
```

## Version Compatibility

### Skyrim Requirements
- **Skyrim SE/AE**: 1.6.1170+ (tested)
- **SKSE**: Latest version recommended
- **SkyUI**: Required for MCM functionality

### Mod Compatibility
- **SkyrimNet**: Required core dependency
- **OAR**: Required for animations
- **Survival Mods**: Compatible (OAR config preserves existing conditions)
- **CACO**: Compatible (OAR config preserves existing conditions)
- **Other AI Mods**: Generally compatible, but may affect action selection

### Save Game Compatibility
- **Upgrades**: Fully compatible from v0.1.0+
- **Downgrades**: Not recommended
- **Clean Saves**: Supported but not required
- **New Games**: Full functionality

## Performance Benchmarks

### v0.4.0 Performance Improvements
- **Idle Script Overhead**: 87.5% reduction
- **Inventory Scanning**: 40-60% faster with optimizations
- **Memory Usage**: Reduced through smart polling
- **Save Game Impact**: Lower script overhead in saves

### Recommended Settings for Performance
- **Member Poll Rate**: 300+ seconds for large mod lists
- **Debug Notifications**: Disable unless needed
- **Performance Logging**: Disable unless debugging
- **Inventory Limits**: Keep default (≤16 items)

---

*This reference material is part of the SkyrimNet iActions wiki. For user guides and technical details, see the other wiki pages.*
