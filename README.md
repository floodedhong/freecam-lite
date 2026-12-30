# Freecam

<img src="icon.png" width="128" alt="Freecam icon">

A super-lightweight client-side **Freecam** native mod for [Horizon](https://github.com/horizon-rust/horizon). Detach your camera and fly through blocks like spectator mode while your body stays exactly where you triggered it.

| | |
|---|---|
| **Mod ID** | `freecam_lite` |
| **Display name** | Freecam |
| **Side** | Client only — the server needs nothing |
| **Built for** | Horizon Nightly 2026-12-29 (`fbf1ec3`), Minecraft 26.4.1, mod API 0.2 |
| **Implementation** | One source file (`src/lib.rs`), no mixins, no extra dependencies |

## Features

- **Fly through blocks** — the camera has no collision, just like spectator mode.
- **Anchored body** — your player stays at the exact position where you pressed the toggle key, including in mid-air. The on-ground state is preserved and restored when you leave Freecam.
- **Smooth motion** — velocity eases toward the target every tick. Pressing a key ramps up smoothly; releasing the movement keys glides to a stop in about 0.4 seconds.
- **Horizontal-only WASD** — W/A/S/D follow camera yaw only and are projected onto the XZ plane. Looking up or down never adds vertical movement.
- **Independent altitude** — Space raises the camera and Left Shift lowers it.
- **Mouse-wheel speed control** — each wheel notch scales flight speed by 1.2× (0.10–8.00 blocks per tick, default 0.50). The chosen speed is saved between sessions.
- **Camera-only mouse look** — moving the mouse turns the Freecam camera, never your body.
- **Safe while active** — scrolling changes speed instead of switching your hotbar slot, and F5 cannot disturb the Freecam view.
- **Restores your view** — exiting restores the camera type you had before entering Freecam (first person or third person).
- **Vanilla sprint stays intact** — outside Freecam, Ctrl-sprinting, the sprint latch, and double-tap-W sprint all keep working.

## Controls

| Input | Action |
|---|---|
| **U** | Toggle Freecam (rebindable in `Options → Controls → Freecam`) |
| **W / A / S / D** | Move horizontally relative to the camera's yaw |
| **Space** | Fly up |
| **Left Shift** | Fly down |
| **Mouse** | Look around (your player's body does not turn) |
| **Mouse wheel** | Change flight speed while Freecam is active |

## Settings

| Setting | Default | Range | Step |
|---|---|---|---|
| `Speed (blocks per tick)` | `0.50` (10 blocks/second) | `0.10`–`8.00` | `0.01` |

The speed can also be changed with the mouse wheel while flying. Each notch multiplies the current speed by 1.2 and rounds to two decimals. The value is stored in Horizon's mod settings.

## How it stays lightweight

Freecam uses only the public Horizon client API — no mixins, no game patches, no extra crates, and no server-side code. The engine hooks are:

`client_tick_post`, `local_player_moved`, `movement_input`, `player_turn`, `camera_type_cycle`, `camera_pose`, and `mouse_scrolling`, plus one key mapping and one range setting.

- `player_turn` redirects mouse deltas to the Freecam camera and cancels turning the body.
- `local_player_moved` corrects the body back to its anchor, zeroes velocity, and restores the on-ground flag each tick.
- `camera_pose` supplies a collision-free position with partial-tick interpolation.

## Install and build

### Requirements

- A Horizon Nightly that contains the native mod API (`0.2`), matching the pin in `horizon-mod.toml` (`[native] horizon = "fbf1ec3..."`, Minecraft 26.4.1).
- Rust and the Horizon launcher with native-mod support for building from source.

Native mods are pinned to one exact Horizon build. After moving `[native]` pins in `horizon-mod.toml` to a newer Nightly, re-check the hook signatures and rebuild.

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

The launcher compiles the mod against the prebuilt game and pinned SDK, installs the result, and selects the new `native-fbf1ec3-<hash>` build for that instance. Launch the game from the launcher afterwards.

### Tests

The pure movement, smoothing, and wheel logic has 7 unit tests:

```sh
cargo test --lib
```

The `.horizon/` SDK folder is intentionally ignored by Git. Restore the pinned SDK into `.horizon/sdk` first if it is missing (for example through `cargo horizon-mod new <dir> --template native` with the pinned Nightly).

## Verified behavior

Tested on an isolated Horizon Nightly 2026-12-29 (`fbf1ec3`) client in a test-terrain world:

- Toggle on: camera switches to a detached third-person view, body stays at the trigger coordinates (`on_ground` preserved, velocity zero).
- Holding W moves the camera smoothly and keeps the body fixed; releasing W glides for a short distance before stopping.
- Moving the mouse turns only the camera; the player's yaw and pitch stay unchanged.
- Space and Left Shift change altitude without moving the body; Shift + W stays at the same height.
- Toggling in mid-air freezes the body at its exact Y coordinate and resumes falling after exit.
- Mouse wheel changes speed while leaving the hotbar slot unchanged; after exit, the wheel controls the hotbar normally and the chosen speed is kept.
- F5 is ignored while Freecam is active; entering from third person restores third person on exit.
- Double-tap W sprint still works when Freecam is inactive.

## Limitations and multiplayer notes

- This is a **view-only** camera. Chunk loading, entity interaction, and targeting still use your body's position and orientation; Freecam does not load chunks or interact at range.
- Only your camera moves. Your body stays still and sends no movement or rotation, so the server sees you standing in place.
- If the server teleports you while Freecam is active, the local anchor may pull you back; leave Freecam before teleporting.
- Triggering in mid-air leaves your body suspended with `on_ground=false`; long pauses may look suspicious to anti-cheat systems. Trigger from the ground or exit quickly in normal play.
- Some servers forbid freecam-style camera movement. Check the server's rules before using it.

## Sources and credits

Freecam uses the well-known freecam logic of popular Freecam mods — detached camera, yaw-relative horizontal flight, independent vertical controls, mouse-wheel speed scaling, and vanilla sprint preservation — adapted for Horizon's native client API. The implementation is derived in part from the MIT-licensed Horizon port **Freecam+**, with behavior also informed by **Freecam 0.4.0** and the original **MinecraftFreecam/Freecam** design.

See [CREDITS.md](CREDITS.md) for the complete reference list, licenses, and what was adapted.

## License

MIT. See [LICENSE](LICENSE).