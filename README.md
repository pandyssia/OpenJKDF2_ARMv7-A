# OpenJKDF2 — ARMv7-A Android fork

![OpenJKDF2 screenshot (from upstream, macOS)](docs/images/screenshot.png)

[Latest ARMv7 releases](https://github.com/pandyssia/OpenJKDF2_ARMv7-A/releases) | [Report a bug in this fork](https://github.com/pandyssia/OpenJKDF2_ARMv7-A/issues) | [Upstream OpenJKDF2](https://github.com/shinyquagsire23/OpenJKDF2)

> **About this fork.** This is a fork of [shinyquagsire23/OpenJKDF2](https://github.com/shinyquagsire23/OpenJKDF2) that adds a **32-bit ARMv7-A (`armeabi-v7a`) Android build for Android 7.0+ (API 24)**. It is developed and tested on the **NVIDIA Shield Tablet K1** (Tegra K1) with the original **NVIDIA Shield Controller**. Upstream's Android build is 64-bit only and needs Android 12. This fork builds **only** the Android ARMv7 configuration. The engine itself follows upstream, so engine bugs that also happen on upstream's platforms are best reported there.
>
> See [Install and set up](#install-and-set-up) for installing and updating, [Controls](#controls) for the controller layout, and [BUILDING.md](BUILDING.md#android-armv7) for building and releasing.

## Install and set up

### Install

Download `OpenJKDF2-<version>-armeabi-v7a.apk` from the [Releases page](https://github.com/pandyssia/OpenJKDF2_ARMv7-A/releases) and install it, either on the tablet (allow installs from unknown sources) or from a PC with `adb install -r <apk>`.

**CPU requirement.** The native code is compiled for the Cortex-A15 generation (VFPv4 with fused multiply-add, hardware integer divide). It runs on the Tegra K1 and on any newer ARM CPU that can run 32-bit apps (Cortex-A7/A15/A17 and every ARMv8 core with 32-bit support). It does not run on older Cortex-A9/A8/A5 devices such as Tegra 2/3.

### Game data

A licensed copy of *Jedi Knight: Dark Forces II* is required. OpenJKDF2 includes no original game assets. You can buy the game from [GOG](https://www.gog.com/game/star_wars_jedi_knight_dark_forces_ii) or [Steam](https://store.steampowered.com/app/32380/STAR_WARS_Jedi_Knight_Dark_Forces_II/). The GOG version is recommended: it is DRM-free and also includes the soundtrack in Ogg Vorbis format.

The game reads its data from `/sdcard/Android/data/org.openjkdf2.app/files/jk1/`. Launch the app once first so that Android creates the `files/` folder, then copy your game folder over from a PC:

```
adb push <your JK folder>/. /sdcard/Android/data/org.openjkdf2.app/files/jk1/
```

Paths and filenames are case-sensitive on Android. The folder should look something like this (`JK.EXE` is not needed on the device):

```
.
├── MUSIC
│   ├── Track12.ogg
│   ├── Track13.ogg
│   ├── Track14.ogg
│   ├── Track15.ogg
│   ├── Track16.ogg
│   ├── Track17.ogg
│   ├── Track18.ogg
│   ├── Track22.ogg
│   ├── Track23.ogg
│   ├── Track24.ogg
│   ├── Track25.ogg
│   ├── Track26.ogg
│   ├── Track27.ogg
│   ├── Track28.ogg
│   ├── Track29.ogg
│   ├── Track30.ogg
│   ├── Track31.ogg
│   └── Track32.ogg
├── episode
│   ├── JK1.gob
│   ├── JK1CTF.gob
│   └── JK1MP.gob
├── player
└── resource
    ├── Res1hi.gob
    ├── Res2.gob
    ├── jk_.cd
    └── video
        ├── 01-02A.SMK
        ├── 03-04A.SMK
        ├── 06A.SMK
        ├── 08-10A.SMK
        ├── 12A.SMK
        ├── 16A.SMK
        ├── 18-19A.SMK
        ├── 21A.SMK
        ├── 23A.SMK
        ├── 25A.SMK
        ├── 27A.SMK
        ├── 33-34A.SMK
        ├── 36A.SMK
        ├── 38A.SMK
        ├── 39A.SMK
        ├── 41-42A.SMK
        ├── 41DA.SMK
        ├── 41DSA.SMK
        ├── 44A.SMK
        ├── 46A.SMK
        ├── 48A.SMK
        ├── 50A.SMK
        ├── 52-53A.SMK
        ├── 54A.SMK
        └── 57A.SMK
```
**Music.** The original soundtrack is played from Ogg Vorbis files, mainly for the GOG and Steam versions of the game. Soundtracks from the original discs load from `MUSIC/1/Track<2..8>.ogg` and `MUSIC/2/Track<2..12>.ogg`. If those files are missing, the game falls back to a GOG track number from `MUSIC/Track<12..32>.ogg`. Dumping the soundtrack from discs at install time is not implemented.

### Updating

Every release is signed with the same key and carries an increasing version code, so a new APK installs over the old one and keeps your game data and saves.

**Do not uninstall to update.** Uninstalling deletes `Android/data/org.openjkdf2.app`, including your game data and saves. If you must uninstall, back it up first with `adb pull /sdcard/Android/data/org.openjkdf2.app/files`.

The installed version is shown in *Settings → Apps → OpenJKDF2* as `<engine version>-armv7.<build number>+<commit>`.

## Controls

The NVIDIA Shield Controller (and other Android gamepads) work out of the box with a modern shooter layout. The on-screen touch controls hide automatically while a physical controller is connected.

| Control | In game |
|---|---|
| Left stick / right stick | Move / look |
| RT / LT | Fire / secondary fire |
| A / B | Jump / crouch |
| X | Use (doors, switches); hold for the Force power wheel |
| Y | Next weapon; hold for the weapon wheel |
| L3 (click left stick) | Previous weapon |
| R3 (click right stick) | Fists or lightsaber (melee) |
| LB | Use selected Force power (hold for Grip, Lightning…) |
| RB | Use selected item |
| D-pad left/right, up/down | Choose Force power, choose item |
| Back (Shield back arrow, Xbox View) | Map; hold for the pause menu |
| Start (Shield ▶, Xbox Menu) | Pause menu |

The layout only uses buttons that the original Shield Controller has (the NVIDIA/Home button stays with Android). Bindings saved by an older build are kept. To switch to this layout, use *Setup → Controls → Joystick → Restore defaults*. In menus, Back and B go back.

### Weapon and Force power wheels

- Hold Y for about a quarter of a second to open the weapon wheel, or hold X to open the Force power wheel.
- While a wheel is open, the game slows to quarter speed (single player), the left stick picks a slot, and releasing the button selects it.
- Weapons are shown as their 3D pickup models, turned to a side view (the selected one spins). Force powers use their HUD icons. Slots have no borders; the selected slot has a warm background.
- A quick tap still does the button's normal job, on release.
- Items work as in the original game: d-pad up/down to choose, RB to use.

### Menus

- The d-pad or left stick moves between controls and adjusts a highlighted slider (hold to repeat). The highlighted slider has a gold outline.
- A on a slider does nothing, so it can't close the page by accident.
- The on-screen keyboard opens only when you press A on a text box (or tap it). B closes it.
- Options that currently have no effect (for example *MSAA alpha to coverage* while MSAA is off) are shown dimmed and can't be selected.
- If a controller is detected but does nothing, capture `adb logcat` while pressing buttons and open an issue. Lines tagged `OpenJKDF2Input` and `SDL Gamepad` show how the controller was recognised.

## Quick save and cheats

**Quick save and load.** On a keyboard, F9 quick-saves and F10 quick-loads (single player). The pad has no default binding for them.

**Cheats and level select.** In single player, the pause menu has a *Cheats* page with:
- toggles for invincibility, disabling enemy AI, flying, no clipping, unlimited ammo and Force, one-hit kills, slow motion and fullbright;
- buttons for all weapons, all items, full health, full Force, revealing the map, Force level-up and light/dark side mastery (DF2 only);
- a list of the episode's levels to jump to, or a button to skip to the next level.

They use the same code as the typed cheat codes.

## Rendering

How the renderer works on the Tegra K1, what was optimized and why, and how to read the profiler: see [docs/K1_RENDERING.md](docs/K1_RENDERING.md).

**Rendering options** are on *Setup → Display → Advanced*. Most are off by default; the exceptions are noted.

- *Single-pass combine*: composites the scene in one pass instead of several. The image is the same, with less memory traffic. It is used when bloom and SSAO are off.
- *HDR lighting* (on by default, needs the single-pass combine): stores the scene in a float format (R11G11B10F) so bright effects add up instead of clipping, and a gentle curve rolls off only the highlights. *Enable Bloom* then uses a much cheaper half-resolution bloom whenever SSAO is off.
- *10-bit scene color*: stores the scene as RGB10_A2 (still 32 bits per pixel) to reduce banding when gamma is raised. Translucent surfaces look slightly brighter in this mode, because the scene's alpha can't be kept at 2 bits.
- *Dither final image*: adds a fine ordered dither after gamma. Needs the single-pass combine.
- *8-bit glow buffer*: with bloom off, stores the glow buffer at 8 bits per channel. It is used automatically while MSAA is on (and bloom is off).
- *Anisotropic filtering* (Off / 2x / 4x / 8x / 16x): keeps textures sharp at steep angles. Needs *Texture filtering* (Display page) on.
- *Anti-aliasing (MSAA)* (Off / 2x / 4x): smooths polygon edges. It can't run together with SSAO: turning MSAA on turns SSAO off, and turning SSAO on turns MSAA off.
- *MSAA alpha to coverage*: with MSAA on, also smooths the edges of see-through textures (grates, fences, railings).
- *Integer menu and HUD scaling* (on by default): draws the 640×480 menus at the largest whole-number scale that fits (2× = 1280×960 on a 1080p screen), so every menu pixel is the same size, instead of stretching them to the full height (2.25×, with uneven pixels). The in-game HUD follows suit: *Setup → Display → HUD scale* is a 1×–4× slider (default 2×), and the classic full-screen HUD path uses 2× instead of 2.25× at 1080p. The in-game 2D buffer is also kept at the full window size; it used to be 960 lines tall and stretched to 1080, which added a 1.125× resample to everything in the HUD. The setting is saved for all players. The multiplayer character screen still uses the full-height layout.
- *Skip GL error checking*: asks the driver for a `KHR_no_error` context, which skips per-call error checks (less CPU per draw call). It applies immediately (the GL context is recreated) and is saved for all players. The log says `GL error checking off (KHR_no_error)` when the driver accepted it.
- *Show performance timings*: shows the GPU time of the scene and post-processing passes, plus frame time, on screen and in `adb logcat` (tag `OpenJKDF2`).
  - It also turns on a built-in CPU profiler. Three more lines (`CPU logic`, `CPU 3D`, `CPU hud`) break each frame into game logic (sound, AI, physics, COG scripts), 3D work (visibility, lights, level geometry, things, render-list submission), first-person weapon, HUD, composite, presentation, input events and buffer swap.
  - Presentation shows the HUD texture upload (`up`) and the GPU-drawn HUD (`ui`) separately. Render-list submission (`sub`) likewise shows its GL calls as `gl`.
  - Values are milliseconds per frame, averaged over one second. The log lines start with `k1prof:`.

**Texture conversion.** With *Texture filtering* on, the world's 256-color textures are converted to true color once, when they are first used, and get mipmaps. This replaces a palette lookup for every pixel. It looks the same up close and shimmers less in the distance.

**Profiling kit.** Each CI run also uploads `OpenJKDF2-armeabi-v7a-arm-profiling-kit`. It contains the NDK's `simpleperf` with a one-click installer and profiling scripts (Windows `.bat`, Mac/Linux `.sh`, or run on the tablet itself) for function-level CPU profiles on a rooted tablet.

## What this fork changes

Compared to upstream:

- 32-bit ARMv7 / API 24 toolchain and build (`build_android_armv7.sh`), and CI that builds, verifies and signs the APK. Upstream's CI for other platforms was removed. Releases are non-debuggable APKs signed with a stable key.
- Fixes for 32-bit ARM: unaligned save/network packet access (it crashed on the first autosave), a 32-bit timer overflow after about 35 minutes of device uptime, and an angle-table bounds check.
- Android 7 compatibility: no `libnativewindow` dependency, and audio falls back from AAudio to OpenSL ES (music was silent on Android 7).
- An OpenGL ES 3.2 context with driver capability logging. GL debug output is off by default because it costs CPU time on every call; set the global setting `Window_bGlDebug` to 1 to turn it on.
- Shaders compile as GLSL ES 3.20 / 3.10 / 3.00 to match the context (CI validates all three).
- Rendering performance work for the Tegra K1: textures converted to true color, the HUD layer cleared and uploaded only where something was drawn (tracked as it is drawn, with no per-frame scan), the automap/target layer skipped when empty, faster fill and copy routines for the 2D layers (fonts, HUD sprites), and the built-in CPU/GPU profiler.
- Shield Controller support: SDL's HIDAPI Shield driver is disabled on Android (it claimed the controller over USB and detached it from Android's input system); real gamepads always take the first joystick slot; and a physical pad overrides a profile's "disable joystick" setting on touch devices.

## Building

See the *Android ARMv7* section of [BUILDING.md](BUILDING.md). The rest of that file covers upstream's other platforms, which this fork does not build.

## Contributing

Bug reports and pull requests for this fork are welcome on [this repository](https://github.com/pandyssia/OpenJKDF2_ARMv7-A/issues). See [AGENTS.md](AGENTS.md) for the build and test loop and the code map, and attach an `adb logcat` capture to crash reports. Engine-wide cleanup work follows upstream's list in [CONTRIBUTING.md](CONTRIBUTING.md).

## Known gaps

- Load Configuration and Save Configuration in *Setup → Controls → Options* are not implemented.

## About OpenJKDF2 (upstream)

OpenJKDF2 is a function-by-function reimplementation of DF2 in C. Files are organized as closely to the original game as possible, based on symbols from the Grim Fandango Remastered Android/Linux/macOS port, plus scattered assertions from various other games. It also contains the original versions of `byacc` and `flex` used for COG script parsing.

**Platforms.** This fork builds and supports exactly one configuration:

| Configuration | Renderer | Description |
| --- | --- | --- |
| ARMv7 Android 7.0+ | OpenGL ES 3.2 | 32-bit `armeabi-v7a` Android (API 24+) build with SDL3 and OpenAL Soft. Tested on the NVIDIA Shield Tablet K1 with the NVIDIA Shield Controller. |

The engine source is shared with upstream, which also targets Windows, macOS, Linux, 64-bit Android, iOS, WebAssembly, Dreamcast and Nintendo DSi. Those platforms are **not built, tested or supported in this fork**; use [upstream OpenJKDF2](https://github.com/shinyquagsire23/OpenJKDF2) for them.

**Methodology and progress.** How the original game was reverse engineered (function by function in IDA), how much of it is reimplemented, and the Windows hook build that runs the reimplementation inside the original `JK.EXE` are covered by the upstream project and its `HOOKS.md`. None of that is part of this fork's Android build.

## See also

- [OpenJones3D](https://github.com/smlu/OpenJones3D): a sister project decompiling *Indiana Jones and the Infernal Machine*, which is based on the same engine and internal libraries.
- [OpenJK](https://github.com/JACoders/OpenJK): a community-maintained open-source engine for *Jedi Outcast* (SP) and *Jedi Academy* (SP and MP), the sequels to Dark Forces II.
