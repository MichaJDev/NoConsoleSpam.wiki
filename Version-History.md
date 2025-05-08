# Version History

This page documents the release history of NoConsoleSpam, with details about changes, improvements, and bug fixes in each version.

## 1.3.0-Release (Current) (and 1.3.1)

**Release Date**: May 2025

**Compatibility**: Minecraft 1.21, Fabric Loader 0.15.10+ & Minecraft 1.20.1, Fabric Loader 0.14.22+

**Changes**:
- Updated for Minecraft 1.21 and 1.20.1
- Upgraded to Fabric Loader 0.15.10 (1.14.x for 1.20.1)
- Improved filtering performance
- Added support for Java 21 (17 for 1.20.1)
- Enhanced filter pattern matching
- Fixed bug with regex pattern handling
- Improved configuration file error handling
- Added more default filter patterns

## 1.2.0

**Release Date**: January 2025

**Compatibility**: Minecraft 1.20.1, Fabric Loader 0.14.22+

**Changes**:
- Added REGEX filter mode
- Introduced saveFilteredMessages option
- Added display notifications
- Fixed UI freezing issues when filtering large volumes of messages
- Improved error handling
- Added more default filter patterns

## 1.1.0

**Release Date**: September 2024

**Compatibility**: Minecraft 1.20.1, Fabric Loader 0.14.22+

**Changes**:
- Added EXACT_MATCH filter mode
- Implemented custom log file path
- Fixed compatibility issues with other logging mods
- Improved configuration system
- Added more filtering options

## 1.0.0

**Release Date**: May 2024

**Compatibility**: Minecraft 1.20.1, Fabric Loader 0.14.21+

**Changes**:
- Initial release
- Basic console spam filtering
- Pattern-based filtering system
- JSON configuration
- Compatible with Minecraft 1.20.1

## Future Plans

Here are some features and improvements planned for future releases:

### Version 1.4.0 (Planned)
- In-game configuration UI
- Filter categories
- Message statistics
- Performance improvements
- Additional filter modes
- Integration with more logging systems

### Version 1.5.0 (Planned)
- Message highlighting for important logs
- Advanced regex pattern builder
- Configuration presets
- Server-client synchronization of filter settings
- Export/import filter configuration

## Version Naming Scheme

NoConsoleSpam follows semantic versioning (MAJOR.MINOR.PATCH):

- **MAJOR**: Significant changes that may affect compatibility
- **MINOR**: New features and improvements that are backwards compatible
- **PATCH**: Bug fixes and minor improvements

Special suffixes:
- **-SNAPSHOT**: Development build, not for general use
- **-Release**: Stable release version
- **-MC[version]**: Indicates specific Minecraft version compatibility