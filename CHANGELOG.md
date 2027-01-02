# Changelog

All notable changes to Freecam (`freecam_lite`) are documented here.

## [0.2.1] - 2027-01-02

### Fixed

- **Player body no longer freezes while Freecam is active.** Removed the old anchor/freeze logic that repeatedly pulled the player back to the entry position and zeroed velocity. Body physics, velocity, knockback, vehicles, and server-authoritative movement continue normally.
- **Elytra gliding continues while Freecam is active.** The body keeps gliding with its existing heading, pitch, and velocity while the detached camera moves independently.
- **Ender pearls now teleport the body while Freecam is active.** Using an ender pearl sends the player to its landing position as usual; hotbar switching and left/right click remain available.
- Movement keys (WASD, Space, Left Shift) and mouse look still control only the Freecam camera and never add body movement input. Smooth deceleration, horizontal-only WASD, mouse-wheel speed control, and Gamma toggling are unchanged.

### Changed

- Rebuilt for **Horizon Nightly 2027-01-01 (`0632bb9`)**, Minecraft 26.4.1, mod API 0.2, pinned SDK `0632bb989214233e82dcd837950a521c15d97d02` and mixins `4b21053b491513f3991272cca1898e39889de06c`.
- Updated `README.md` and `CREDITS.md` to document the body-simulation behavior and new pinned SDK. This version remains **exact-build-only** because the Gamma boost uses a `[[native.mixin]]`.

### Verified

- `cargo test --lib`: 8/8 unit tests pass.
- Isolated Horizon Nightly 2027-01-01 native build tests: Freecam camera movement, elytra glide continuing during Freecam, ender pearl teleport during Freecam, and Gamma on/off brightness toggling.

## [0.2.0] - 2026-12-30

### Added

- Built-in **Gamma boost** (`G` toggle): default 1500% brightness, adjustable from 1.0 to 15.0 in mod settings, applied through one small native mixin without changing `options.txt` brightness.
- Gamma and Freecam work independently; both start off each launch.
- Built for Horizon Nightly 2026-12-29 (`fbf1ec3`), Minecraft 26.4.1, mod API 0.2.

## [0.1.0] - 2026-12-30

### Added

- Initial release of the lightweight client-side Freecam native mod for Horizon.
- Collision-free detached camera, horizontal yaw-relative WASD movement, Space/Left Shift altitude control, smooth glide after releasing keys, mouse-wheel speed scaling, mouse look that does not turn the body, F5 blocking, and previous camera mode restoration on exit.
