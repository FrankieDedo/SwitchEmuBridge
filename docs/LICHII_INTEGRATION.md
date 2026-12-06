# Building the bridge into Lichii

SwitchEmuBridge's integration is in [Lichii-bridge](https://github.com/FrankieDedo/Lichii-bridge), branch
`lichii-bridge`: a fork of [Lichii](https://github.com/zortos293/lichii) (branch `nx2`) with the bridge
built in. Lichii descends from Eglantine and Eden, so the same changes also apply to other emulators of
that family with small adjustments (an earlier version runs in
[PokeDinner](https://git.eden-emu.dev/Franseven/PokeDinner-a-Eglantine-Fork), a fork of Eglantine).
This page lists what they touch.

## Overview

```
 renderer_vulkan ──► Common::EBridge::SubmitVideo ─┐
 sink_stream     ──► Common::EBridge::SubmitAudio ─┼──► EBridge::BridgeService ──► ebridge::Host ──► Switch
 emulated_controller ► SubmitRumble ───────────────┘          │                     (this repository)
                                                              ▼
                              InputCommon::VirtualGamepad (player 1 and handheld)
```

- `common/ebridge_hooks.{h,cpp}`: the sinks. The frontend installs them; the renderer, audio and HID code
  feed them. `WantsVideo()` / `WantsAudio()` are a single atomic load, so nothing is copied unless a
  console is connected.
- `lichii/ebridge_service.{h,cpp}`: owns the `ebridge::Host`, turns the console's input into the virtual
  gamepad, forwards rumble, keeps the game list and status, and sends grey frames when no game is running.
- `externals/ebridge/`: the host library from this repository (`host/` and `common/`).

## Changes in the emulator

| File | Change |
|---|---|
| `src/common/CMakeLists.txt` | adds `ebridge_hooks.cpp/.h` |
| `CMakeLists.txt` | the `ENABLE_EBRIDGE` option |
| `src/lichii/CMakeLists.txt` | with `ENABLE_EBRIDGE`: adds `ebridge_service.cpp/.h`, `add_subdirectory(externals/ebridge)`, links `ebridge`, defines `YUZU_EBRIDGE` |
| `src/video_core/renderer_vulkan/renderer_vulkan.{h,cpp}` | after each frame is composited, draws it into a 1280x720 BGRA image (HDR output tone-mapped to SDR, as for screenshots) and reads it back through 3 buffers checked with `scheduler.IsFree`, so the renderer never waits |
| `src/audio_core/sink/sink_stream.cpp` | sends the mixed output to the bridge, then zeroes it: the PC stays quiet while the console plays |
| `src/hid_core/frontend/emulated_controller.cpp` | forwards the game's vibration for each player |
| `src/lichii/main_window.{h,cpp}` | starts the bridge, shows the pairing PIN, rebuilds the game list from the game list model (name, path, program ID, columns, icon) when the list finishes loading and when a game starts or stops, launches games through `OnGameListLoadFile`, and reports the status (booting, shader progress from `LoadProgress` including the shader precache, running on the first frame, errors, idle when emulation stops) |

## Controls

The emulator's virtual gamepad is always connected to the players
(`EmulatedController::LoadVirtualGamepadParams()`): port 0 is player 1, port 8 is handheld mode.
The bridge writes both, so the game sees the console whatever the controller setup. Bit N of the
protocol's button mask is `VirtualGamepad::VirtualButton` N. Touch points use IDs offset by 100 so they
don't clash with the mouse.

## Dependencies

The host library uses the emulator's FFmpeg and Opus. The FFmpeg bundled with Eden-based Windows builds
only has the decoders NVDEC needs, so on Windows the library also encodes through Media Foundation
(the GPU encoder, or Microsoft's software one), which only needs Windows. On Linux and macOS the system
FFmpeg normally has `libx264`; without an H.264 encoder the bridge connects
but sends no video.

## Building Lichii-bridge

With MSYS2 UCRT64 on Windows (the same packages as in the [README](../README.md#building), plus Qt 6):

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DENABLE_EBRIDGE=ON -DENABLE_WERROR=OFF
cmake --build build --target lichii
```

`-DENABLE_WERROR=OFF` is needed with GCC because one of Lichii's own files,
`src/common/nx2_sampler.cpp`, fails `-Werror=cast-function-type`. The bridge's files build without
warnings.

## Still to do before proposing it upstream

- A settings entry to turn the bridge on and off at run time (at build time there is `ENABLE_EBRIDGE`,
  on by default with the Qt frontend).
- Fetch the library through CPM from a tagged release of this repository instead of copying it.
- Build checks with MSVC and on Linux (so far only built with MSYS2 GCC on Windows).
- The OpenGL renderer has no video tap yet: only Vulkan streams.

## License

Lichii, Eglantine and Eden are GPLv3, and the yuzu files they use are GPL-2.0-or-later. This repository
is GPL-3.0-or-later, so the library can be built into them.
