# Changelog

All notable changes to this project will be documented in this file.
## [1.0.3] - 2026-12-24
### Fixed
- Save handling of Rouvy version 4.8.4. that increased the request message frequency, potentially overloading Tacx firmware: 
	1) Excessive FE-C resistance writes 
	2) Repeated acknowledged user-configuration writes
### Changed
- Improved haptic feedback slightly, to better align with not linear human tactile perception, using a mild curve.
- Deleted all calls to `<name>_Service->start();` --> was deprecated since NimBLE 2.4.0 
### Added

## [1.0.2] - 2026-01-09
### Fixed
- Write and discovery errors are reported with connection to the latest Simcline-V2 version when ZVS is enabled!
- **Corrected** wrong setting of `server_VS_SYNCRX_Chr` from **NIMBLE_PROPERTY::WRITE** to **NIMBLE_PROPERTY::WRITE_NR**
### Changed

### Added

## [1.0.1] - 2025-12-20
### Fixed
- Rouvy connection failed! Compatibility with Rouvy is now fully realized by fine tuning the specific Rouvy needs during initial connection handshaking.
### Changed
- Minor cosmetic modifications.
### Added
- Optional is **Haptic Feedback** now, when shifting. This allows for a subtle and short vibration or resistance “tap” in the Tacx Neo trainer that is induced everytime when you (virtually) change gears.

## [1.0.0] - 2025-09-16
### Fixed

### Changed

### Added
Initial code release
