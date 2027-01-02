# Freecam

A super-lightweight client-side **Freecam** native mod for [Horizon](https://github.com/horizon-rust/horizon), with a built-in **Gamma** boost. Detach your camera and fly through blocks like spectator mode while your body keeps running normal game physics.

| | |
|---|---|
| **Mod ID** | `freecam_lite` |
| **Display name** | Freecam |
| **Version** | 0.2.1 |
| **Changelog** | [CHANGELOG.md](CHANGELOG.md) |
| **Side** | Client only — the server needs nothing |
| **Built for** | Horizon Nightly 2027-01-01 (`0632bb9`), Minecraft 26.4.1, mod API 0.2 |
| **Implementation** | `src/lib.rs` + one tiny mixin (`src/mixins/gamma.rs`), no extra crates |

## Features

### Freecam

- **Fly through blocks** — the camera has no collision, just like spectator mode.
- **Body keeps simulating** — only the camera detaches. Elytra gliding, falling, vehicles, knockback, and server teleports such as ender pearls keep working normally; the body is never pinned, reverted, or velocity-zeroed.
- **Smooth motion** — velocity eases toward the target every tick. Pressing a key ramps up smoothly; releasing the movement keys glides to a stop in about 0.4 seconds.
- **Horizontal-only WASD** — W/A/S/D follow camera yaw only and are projected onto the XZ plane. Looking up or down never adds vertical movement.
- **Independent altitude** — Space raises the camera and Left Shift lowers it.
- **Mouse-wheel speed control** — each wheel notch scales flight speed by 1.2× (0.10–8.00 blocks per tick, default 0.50). The chosen speed is saved between sessions.
- **Camera-only mouse look** — moving the mouse turns the Freecam camera, never your body. While gliding, your body continues on its existing heading; the camera does not steer the elytra.
- **Safe while active** — scrolling changes speed instead of switching your hotbar slot, and F5 cannot disturb the Freecam view.
- **Restores your view** — exiting restores the camera type you had before entering Freecam (first person or third person).
- **Vanilla sprint stays intact** — outside Freecam, Ctrl-sprinting, the sprint latch, and double-tap-W sprint all keep working.

### Gamma boost

- **Press G to toggle boosted gamma** — default **1500%** (`15.0`), the familiar fullbright-style Gamma range. This is independent of Freecam: it works while walking or while flying, and it has its own key.
- **Adjustable in mod settings** — `Gamma boost` ranges from `1.0` to `15.0` in steps of `0.1`. `1.0` is the vanilla 100% brightness cap; `15.0` is 1500%.
- **Leaves your video setting alone** — unlike changing the vanilla Brightness slider, turning Gamma on does not write to `options.txt` or leave your normal brightness blinding. Turning it off restores your configured brightness on the next tick.
- **Cheap to run** — one mixin runs at the top of `Game::hold_fullbright` each tick and writes the chosen value to the renderer's lightmap gamma. There is no extra render pass and no per-frame allocation.
- **Starts off each launch** — the toggle is session-only. Your chosen Gamma level is saved in Horizon's mod settings.

## Controls

| Input | Action |
|---|---|
| **U** | Toggle Freecam (rebindable in `Options → Controls → Freecam`) |
| **W / A / S / D** | Move horizontally relative to the camera's yaw |
| **Space** | Fly up |
| **Left Shift** | Fly down |
| **Mouse** | Look around (your player's body does not turn) |
| **Mouse wheel** | Change flight speed while Freecam is active |
| **G** | Toggle the Gamma boost (rebindable in `Options → Controls → Freecam`) |

## Settings

| Setting | Default | Range | Step |
|---|---|---|---|
| `Speed (blocks per tick)` | `0.50` (10 blocks/second) | `0.10`–`8.00` | `0.01` |
| `Gamma boost (1.0 = 100% vanilla max)` | `15.0` (1500%) | `1.0`–`15.0` | `0.1` |

The flight speed can also be changed with the mouse wheel while flying. Each notch multiplies the current speed by 1.2 and rounds to two decimals. Both values are stored in Horizon's mod settings.

## How it stays lightweight

Freecam uses Horizon's public client API for all gameplay logic, plus one small native mixin for Gamma. There are no extra crates and no server-side code.

API hooks: `client_tick_post`, `movement_input`, `player_turn`, `camera_type_cycle`, `camera_pose`, and `mouse_scrolling`, plus two key mappings and two range settings.

- `movement_input` clears walking/jumping input while Freecam is active so WASD, Space, and Left Shift only move the camera. The body's simulation, velocity, gliding, vehicles, and server teleports are left untouched.
- `player_turn` redirects mouse deltas to the Freecam camera and cancels turning the body.
- `camera_pose` supplies a collision-free position with partial-tick interpolation.
- The `gamma_level` native mixin (`HEAD` of `horizon_client::game::options::Game<'_>::hold_fullbright`) writes `renderer.gamma` from the mod's Gamma state each tick, or puts the normal setting back when Gamma is off.

## Install and build

### Requirements

- A Horizon Nightly that contains the native mod API (`0.2`), matching the pin in `horizon-mod.toml` (`[native] horizon = "0632bb9..."`, Minecraft 26.4.1).
- Rust and the Horizon launcher with native-mod support for building from source.

Because `[[native.mixin]]` injects into a specific engine function, this mod is **exact-build-only**: it is pinned to Horizon `0632bb989214233e82dcd837950a521c15d97d02` (Nightly 2027-01-01, `0632bb9`) and rebuilds for that Nightly. After updating Horizon, check the target function and pinned revision, then rebuild.

### Install from GitHub in Horizon Launcher

In the launcher, open **Mods**, choose **Add from GitHub**, and enter:

```text
https://github.com/floodedhong/freecam-lite
```

Build/select the native mod in the launcher, then start the game. Or from a terminal:

```sh
horizon-launcher mods add-github https://github.com/floodedhong/freecam-lite --trust-native-code
```

Native mods run with your user rights and are not sandboxed, so only build code you trust. GitHub installs are not reviewed by the Horizon registry.

### Build from source

With a checkout of this repository, run the launcher's native build:

```sh
horizon-launcher native-build /path/to/Freecam --instance <your-instance> --trust-native-code
```

The launcher compiles the mod against the prebuilt game and pinned SDK, installs the result, and selects the new `native-0632bb9-<hash>` build for that instance (the launcher may label it as "… update, with your mods"). Launch the game from the launcher afterwards.

### Tests

The pure movement, smoothing, wheel, and gamma-clamping logic has 8 unit tests:

```sh
cargo test --lib
```

The `.horizon/` SDK folder is intentionally ignored by Git. Restore the pinned SDK into `.horizon/sdk` first if it is missing (for example through `cargo horizon-mod new <dir> --template native` with the pinned Nightly).

## Verified behavior

Tested on an isolated Horizon Nightly 2027-01-01 (`0632bb9`) native build:

- Toggle Freecam on with U: camera switches to a detached view; holding W moves the camera smoothly while the body's physics and velocity keep running.
- With an elytra, gliding continues while Freecam is active and the camera moves independently.
- Right-clicking an ender pearl while Freecam is active lands the body at the pearl's landing position.
- At midnight, pressing G turns the dark night scene to daylight-level brightness without changing `options.txt` (`gamma` stayed `0.5`); pressing G again restores the original dark view.
- Freecam and Gamma work independently: U controls the camera, G controls brightness.
- All 8 unit tests pass, including the Gamma range clamp test.

## Limitations and multiplayer notes

- Freecam is a **view-only** camera. Chunk loading, entity interaction, and targeting still use your body's position and orientation; Freecam does not load chunks or interact at range.
- While Freecam is active, WASD, Space, Left Shift, and the mouse belong to the camera. Your body receives no walking, jumping, or turning input, but its normal physics and velocity continue — elytra gliding, falling, vehicles, knockback, and server teleports (such as ender pearls) still take effect.
- In elytra flight, Freecam does not steer your body: it keeps gliding with the heading, pitch, and velocity it had when you entered Freecam.
- Server teleports and physics-driven movement remain server-authoritative; high latency can still cause the server to correct your position.
- Gamma changes how your client draws the vanilla lightmap. Heavy shader packs may compute brightness differently, and the boost does not change fog, Darkness, or Night Vision effects.
- Some servers forbid freecam or gamma/fullbright-style brightness boosts. Check the server's rules before using either feature.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full release history.

### 0.2.1 — 2027-01-02

- Fixed the player body freezing in place while Freecam is active — body physics, velocity, elytra gliding, vehicles, and server teleports now continue normally.
- Fixed ender pearls not teleporting the body while Freecam is active.
- Rebuilt for Horizon Nightly 2027-01-01 (`0632bb9`), Minecraft 26.4.1, mod API 0.2.

## Sources and credits

Freecam uses the well-known freecam logic of popular Freecam mods — detached camera, yaw-relative horizontal flight, independent vertical controls, mouse-wheel speed scaling, and vanilla sprint preservation — adapted for Horizon's native client API. The implementation is derived in part from the MIT-licensed Horizon port **Freecam+**, with behavior also informed by **Freecam 0.4.0** and the original **MinecraftFreecam/Freecam** design. Unlike classic Freecam mods that keep the body stationary, this mod only detaches the camera and suppresses body input; it deliberately leaves body simulation and velocity untouched so gliding and server teleports keep working.

The Gamma boost follows the common client Gamma convention popularized by **Gamma Utils**, **Full Brightness Toggle**, and **Better Gamma**: default G toggle, 100%–1500% Gamma range, and leaving the vanilla Brightness setting untouched. No code or assets were copied from those projects. See [CREDITS.md](CREDITS.md) for the complete reference list, licenses, and what was adapted.

## License

MIT. See [LICENSE](LICENSE).