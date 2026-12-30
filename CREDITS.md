# Credits and sources

Freecam (`freecam_lite`) is a lightweight, mixin-free client-side rewrite that uses the well-known freecam logic of popular Freecam mods. This file records which projects and documents were referenced and how each was used.

## Reference mods and logic

### Freecam+ for Horizon (v2.0.2) — primary logic reference and adapted code

- **Author:** `_idom_`
- **Listing:** <https://playhorizon.dev/mods/freecam_plus>
- **License:** MIT, Copyright (c) 2026 umbx-dot
- **How it was used:**
  - Project layout and UI conventions, including the default toggle key **U**, the icon (`icon.png`), and the MIT license notice, which is retained in [LICENSE](LICENSE).
  - Established freecam logic adapted for this rewrite: yaw-projected horizontal WASD math with normalized diagonals, independent vertical input, mouse-turn scaling (`0.15` degrees per mouse unit, pitch clamped to ±90°), camera pose interpolation (`previous` → current at partial tick), mouse-wheel scaling by `1.2`, and speed clamping/range conventions.
  - The `Sprint` double-tap-forward state machine and `movement_input` handling that preserves vanilla sprint while Freecam is inactive.
  - Cancelling the mouse-wheel event while Freecam is active so scrolling changes speed without switching the hotbar slot.
- **What changed in this project:** all code was consolidated into a single `src/lib.rs`; the mixin from Freecam+ was removed in favor of Horizon's `player_turn`, `camera_type_cycle`, and other public client hooks; body anchoring with on-ground preservation was added; vertical motion was separated from WASD; exponential velocity smoothing/glide was added; F5 cycling is blocked while active; and the previous camera type is restored on exit.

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

## Platform and documentation references

- **Horizon** — <https://github.com/horizon-rust/horizon>, commit `fbf1ec3bd1fa6b7749fb4e9c66f58f94a2e6c5b6` (pinned in `horizon-mod.toml`): mod API source and signature reference, plus the modding documentation under `docs/modding/` (including `src/concepts/native-route.md`) and `docs/launcher-commands.md` for `native-build` and GitHub install behavior.
- **Horizon native-mod template / SDK** — generated with `cargo horizon-mod new <dir> --template native` for the `nightly-2026-12-29` build (`api = "0.2"`), providing the `horizon-mod-api` crate and build metadata used by `Cargo.toml`.

## License and attribution

- `icon.png` is copied from Freecam+ for Horizon (MIT, Copyright (c) 2026 umbx-dot).
- `LICENSE` retains the original MIT copyright notice from Freecam+ and adds the copyright notice for this rewrite (Copyright (c) 2026 FloodedHong).
- All other source code and documentation in this repository were written for this project, with the adaptations described above.