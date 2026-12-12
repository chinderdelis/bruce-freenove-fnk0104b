# Changelog

All notable changes to this project are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [v0.1.4] - 2026-12-12

### Changed
- Updated upstream base to Bruce `dev` @ `6c8ae73470bdac71320b749105a3291f476445f9`
  (2026-12-08; includes the merged #3158 menu/touch rework).
- Regenerated the board-only patch 0001 against the new locked commit.

### Fixed
- Board patch re-validated against the new locked commit.

## [v0.1.3] - 2026-11-22

### Changed
- Updated upstream base to Bruce `dev` @ `b8207a08c1fa6323b4591f39532d28033ac963e9`
  (2026-11-19; includes the merged #3115 touch/brightness fixes).
- Regenerated patch 0001 as **board-only**: the FT6X36 read and brightness-menu
  fixes now come from upstream (#3115), so `settings.cpp` and `touch.cpp` are no
  longer patched.
- Bumped `actions/download-artifact` to v8 (#10).

### Fixed
- Board patch re-validated against the new locked commit.

## [v0.1.2] - 2026-11-19

### Changed
- Updated upstream base to Bruce `dev` @ `fa6bcbf3563adc597b4bef908ae7f8f2d0b405ce`
  (2026-11-17; includes #3070, #3072 and the latest BLE/SD/WiFi fixes).
- Dropped patches 0002 and 0003: the config-dump and battery CLI fixes are now
  upstream.
- Regenerated patch 0001 for the new base (board, 4-bit SDMMC, FT6X36 read and
  brightness menu fixes), excluding the upstream CI workflow.
- Built locally (Freenove + ES3C28P regression) and sanity-checked on hardware:
  serial CLI (`battery`, `led`, `i2c`, `tone`, `settings`), WiFi AP/WebUI,
  BLE iBeacon, SD mount/list (read-only) and touch/brightness menu. SD
  write/format paths were not re-tested.

### Fixed
- Rebased the board patch onto current `dev` and re-validated it against the
  locked commit.

## [v0.1.1] - 2026-11-14

### Changed
- Updated upstream base to Bruce `dev` @ `4f434aee38cbc90c022eaac376c4bf286a2e6be2` (1.17, includes #3082).
- Dropped patch 0004 (USBSerial `vprintf` fix): already merged upstream.

### Fixed
- Patch 0001 verified against the new upstream base.

## [v0.1.0] - 2026-11-11

Initial community build for the Freenove FNK0104B (FNK0104AB), based on Bruce
`dev` @ `22e72a1ba812ab19c9e1fc63dd1cbf467780d576`.

### Included patches

- `0001-board-freenove-fnk0104b.patch` — board fixes (RGB LED GPIO42, battery
  ADC GPIO9, 4-bit SDMMC, shared touch/codec I2C, backlight/PWM and poweroff,
  FT6X36 read, brightness menu, PR CI entry).
- `0002-config-no-serial-dump.patch` — stop dumping the config JSON to USB-CDC
  on every save (fixes UI freezes when no serial monitor is attached).
- `0003-cli-battery-command.patch` — new `battery` / `bat` serial command.
- `0004-usbserial-vprintf-fix.patch` — forward `va_list` to
  `Print::vprintf()` so formatted CLI output prints values instead of addresses.

Upstream pull requests: #3070, #3071, #3072, #3073.

[Unreleased]: https://github.com/chinderdelis/bruce-freenove-fnk0104b/compare/v0.1.4...HEAD
[v0.1.4]: https://github.com/chinderdelis/bruce-freenove-fnk0104b/releases/tag/v0.1.4
[v0.1.3]: https://github.com/chinderdelis/bruce-freenove-fnk0104b/releases/tag/v0.1.3
[v0.1.2]: https://github.com/chinderdelis/bruce-freenove-fnk0104b/releases/tag/v0.1.2
[v0.1.1]: https://github.com/chinderdelis/bruce-freenove-fnk0104b/releases/tag/v0.1.1
[v0.1.0]: https://github.com/chinderdelis/bruce-freenove-fnk0104b/releases/tag/v0.1.0
