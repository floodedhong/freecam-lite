# Credits and sources

Freecam (`freecam_lite`) is a lightweight client-side mod that combines popular Freecam movement logic with a Gamma boost. This file records which projects and documents were referenced and how each was used. No third-party art assets or icons are included in this repository.

## Freecam reference mods and logic

### Freecam+ for Horizon (v2.0.2) — primary logic reference and adapted code

- **Author:** `_idom_`
- **Listing:** <https://playhorizon.dev/mods/freecam_plus>
- **License:** MIT, Copyright (c) 2026 umbx-dot
- **How it was used:**
  - Project layout and UI conventions, including the default toggle key **U**, and the MIT license notice, which is retained in [LICENSE](LICENSE) for the adapted code.
  - Established freecam logic adapted for this rewrite: yaw-projected horizontal WASD math with normalized diagonals, independent vertical input, mouse-turn scaling (`0.15` degrees per mouse unit, pitch clamped to ±90°), camera pose interpolation (`previous` → current at partial tick), mouse-wheel scaling by `1.2`, and speed clamping/range conventions.
  - The `Sprint` double-tap-forward state machine and `movement_input` handling that preserves vanilla sprint while Freecam is inactive.
  - Cancelling the mouse-wheel event while Freecam is active so scrolling changes speed without switching the hotbar slot.
- **What changed in this project:** all Freecam gameplay code is consolidated in `src/lib.rs`; the Freecam+ mixin was not carried over in favor of Horizon's `player_turn`, `camera_type_cycle`, and other public client hooks; body simulation and velocity are left untouched while only body movement input is suppressed, so elytra gliding and server teleports keep working; vertical motion was separated from WASD; exponential velocity smoothing/glide was added; F5 cycling is blocked while active; and the previous camera type is restored on exit.

### Freecam for Horizon v0.4.0 — behavioral reference

- **Author:** hakergeniusz
- **License:** MIT, Copyright (c) 2026 hakergeniusz; Copyright (c) 2021 the Freecam authors (<https://github.com/MinecraftFreecam/Freecam>)
- **How it was used:** reviewed as a reference for Horizon native freecam behavior and compatibility expectations (detached camera, visible body, blocking F5 camera cycling, camera interpolation, and the native-mod layout). No source files or assets were copied from this project.

### Freecam by MinecraftFreecam — original design lineage

- **Repository:** <https://github.com/MinecraftFreecam/Freecam>
- **Modrinth:** <https://modrinth.com/mod/freecam>
- **License:** MIT, Copyright (c) 2021 the Freecam authors
- **How it was used:** design lineage for the popular Freecam formula followed by its Horizon ports and, in turn, by this mod: a camera detached from a stationary player, horizontal yaw-relative movement, Space/Shift vertical flight, speed scaling, and mouse look that does not turn the player. No Java source code was copied directly.

### Freecam+ namesake note

Some other Minecraft mods and Roblox tools are also named "Freecam+". This project is specifically based on the Horizon native mod by `_idom_` linked above, and on the MinecraftFreecam lineage; unrelated products with the same name were not used.

## Gamma reference mods and design

### Gamma Utils (Fullbright)

- **Modrinth:** <https://modrinth.com/mod/gamma-utils>
- **CurseForge:** <https://www.curseforge.com/minecraft/mc-mods/gamma-utils>
- **How it was used:** behavioral reference for the familiar Gamma feature set: **G** toggles Gamma, the boosted level is expressed as a percentage where **100% = 1.0** is the vanilla brightness cap and **1500% = 15.0** is the default, and the Gamma value can be raised well above the vanilla slider. No code or assets were copied.

### Full Brightness Toggle

- **Modrinth:** <https://modrinth.com/mod/full-brightness-toggle>
- **How it was used:** behavioral reference for the default key **G**, the default **1500%** Gamma level, the configurable **1.0–15.0** range, and the principle of leaving the player's normal brightness setting untouched. No code or assets were copied.

### Better Gamma (Fullbright / Gamma)

- **Modrinth:** <https://modrinth.com/mod/bettergamma>
- **How it was used:** behavioral reference for the "do not write your brightness into `options.txt`" approach: the boosted value is applied only while the toggle is on, so turning the mod off leaves the player's real video settings alone. No code or assets were copied.

### Horizon renderer and Gamma implementation

- **Horizon:** <https://github.com/horizon-rust/horizon>, commit `0632bb989214233e82dcd837950a521c15d97d02` (Nightly 2027-01-01, `0632bb9`), license LGPL-3.0.
- **How it was used:** read the pinned engine's source to confirm how the existing brightness option is stored and applied. In particular:
  - `crates/horizon-client-render/src/gfx.rs` (`vanilla_lightmap_pixels` / `lightmap_table`) confirmed that the renderer's `gamma` value is used directly in the lightmap curve and can take values above `1.0` without modifying `options.txt`.
  - `crates/horizon-client/src/game/interface/options.rs` (`Game::hold_fullbright`) confirmed that the function runs every tick and only touches `renderer.fullbright`, making it a stable, once-per-tick place to write `renderer.gamma` from the mod's Gamma state.
- **What was added in this project:** `src/mixins/gamma.rs` is a new helper written for this mod; it reads the mod's Gamma enabled flag and level and writes the renderer's `gamma` value. No Horizon engine source code was copied into this repository.

## Platform and documentation references

- **Horizon** — <https://github.com/horizon-rust/horizon>, commit `0632bb989214233e82dcd837950a521c15d97d02` (Nightly 2027-01-01, `0632bb9`, pinned in `horizon-mod.toml`): mod API source and signature reference, modding documentation under `docs/modding/` (including `src/concepts/native-route.md` and `src/concepts/native-route/2-mixins.md`), and `docs/launcher-commands.md` for `native-build` and GitHub install behavior. The `local_player_moved`, `player_turn`, and remote-tick sources were also reviewed to confirm how local body physics, gliding, and server teleports interact with detached cameras.
- **Horizon native-mod template / SDK** — generated with `cargo horizon-mod new <dir> --template native` for the `nightly-2027-01-01-0632bb9` build (`api = "0.2"`), providing the `horizon-mod-api` crate and build metadata used by `Cargo.toml`.
- **Horizon mixin documentation** — `horizon-mixins` revision `4b21053b491513f3991272cca1898e39889de06c` (the revision pinned by the SDK's `[native] mixins` field), used to confirm `HEAD` injection, helper signatures, and `&mut *self` bindings.

## License and attribution

- No third-party art assets or icons are included in this repository.
- `LICENSE` retains the original MIT copyright notice from Freecam+ and adds the copyright notice for this rewrite (Copyright (c) 2026 FloodedHong).
- All other source code and documentation in this repository were written for this project, with the adaptations described above.