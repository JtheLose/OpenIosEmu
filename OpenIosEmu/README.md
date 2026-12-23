# OpenIosEmu

OpenIosEmu is a from-scratch iOS emulator for Windows, written in C++20. It runs 32-bit ARM/Thumb-2 apps built for older iOS versions (roughly iPhone OS 3.x / iOS 4), and work has started on 64-bit ARM64 support. It does not use code or binaries from existing emulators.

This is still an early project, so expect missing framework calls, occasional crashes, and features that only work for the apps I've had time to test.

## What works today

- **Launcher** – a GDI+ borderless window with a library list, app preview card, and settings panel (window scale, FSR upscaling, sound, FPS display, fullscreen, keyboard controls). You can load `.ipa`, `.zip`, or `.app` files with the Load button or by dropping them on the window, and remove entries with **Remove from library**. Settings and the library are kept in `work/settings.ini` and `work/library.txt`.
- **Encryption and arch detection** – the launcher checks each listed app's Mach-O binary. FairPlay-encrypted apps show an *Encrypted* badge and **Can't run** instead of Play, and ARM64-only apps show an *ARM64* badge. The loader also refuses encrypted binaries instead of trying to execute them.
- **Keyboard controls** – any key can be mapped to a touch position on the 480x320 screen, either as a tap or a press-drag-release gesture. You can edit mappings from Settings or press **F2** while a game is running to place them directly on the live screen. Bindings are saved in `work/settings.ini` (`keyboard=1`, `bind=KEY X1 Y1 X2 Y2`).
- **ARM32 / Thumb / Thumb-2 CPU** – ARM and Thumb instruction sets with Thumb-2, VFPv3 single/double, DSP/media instructions, saturating and parallel arithmetic, exclusives, barriers, and the usual Thumb interworking. There is a built-in self-test fixture for all three modes (394 checks at the moment).
- **ARM64 CPU (work in progress)** – a standalone AArch64 interpreter is in `src/arm64.h` and `src/zz_arm64.cpp`. It handles the core integer instruction set and has its own fixture tests, but it is not wired into the app loader/runtime yet.
- **Mach-O loader** – 32-bit Mach-O with FAT slice selection, dyld-style external relocations, lazy and non-lazy symbol binding, Objective-C class discovery, and data-symbol handling for notification/key constants.
- **Objective-C runtime** – the old GCC/ARM ABI used by early iOS: class registration, method caches, message dispatch, `objc_msgSendSuper2`, `objc_msgSend_stret`, property helpers, `+initialize`, and C++ SjLj exceptions.
- **Frameworks** – partial Foundation and UIKit (strings, collections, files, bundles, timers, notifications, views, controls, touch input), plus CoreFoundation, MediaPlayer/AudioToolbox stubs, SystemConfiguration, and a software OpenAL mixer.
- **OpenGL ES 1.1 on OpenGL 3.3** – a small fixed-function pipeline built on shaders, FBO/renderbuffer and EAGL support, PVRTC textures, rotated presentation to the Win32 window, and optional AMD FSR 1.0 upscaling.
- **Apps** – I've tested 2D and 3D OpenGL ES 1.1 apps through their title screens, menus, cutscenes/loading, and gameplay, including touch controls, virtual joysticks, and keyboard-to-touch mappings.

## Current limitations

- FairPlay-encrypted apps can't run. The launcher flags them and the loader rejects them; decrypted or DRM-free builds are required.
- 64-bit apps aren't runnable yet. The ARM64 CPU core is getting there, but the 64-bit loader, Objective-C/runtime ABI, and modern iOS frameworks still need to be written.
- Video playback is a placeholder (`MPMoviePlayerController` advances fixed panels instead of decoding H.264).
- AudioToolbox's `AudioQueue` / `AudioFileStream` are stubs. Some apps log parser errors, but their audio normally still plays through OpenAL.
- Many newer UIKit/Foundation classes and methods are missing.

## Building

You need Visual Studio with the MSVC toolchain and the Windows SDK. Run:

```
build.bat
```

That produces `OpenIosEmu.exe`.

Run `OpenIosEmu.exe` with no arguments to open the launcher, or run an app directly with:

```
OpenIosEmu.exe --emu "<path to .app>" [--scale 1..4] [--fps] [--mute] [--fsr] [--fullscreen]
```

The window title becomes `OpenIosEmu - <CFBundleDisplayName>` (falling back to CFBundleName or the bundle folder). Scratch data lives in `..\work` relative to the executable: `work/sandbox`, `work/apps`, `work/emu.log`, etc.

To run the CPU self-tests, set `OPENIOSEMU_THUMBTEST=1` and launch emulator mode with any valid app path.

## Layout

- `src/arm32.*`, `src/thumbtest.cpp`, `src/thumbfix_data.h`, `src/armfix_data.h` – ARM32/Thumb-2 CPU and its test fixtures
- `src/arm64.h`, `src/zz_arm64.cpp`, `src/arm64fix_data.h` – ARM64 CPU core (in progress) and fixture tests
- `src/mem.cpp` – guest memory, runtime allocator, and heap
- `src/loader.cpp` – Mach-O loader, relocations, encryption checks, data symbols
- `src/objc.*` – Objective-C runtime
- `src/imports.cpp` – import registry and libc/libgcc/libstdc++/pthread shims
- `src/foundation.*`, `src/compat.cpp` – Foundation and compatibility shims
- `src/uikit.cpp` – UIKit, run loop, input, and the F2 mapping overlay
- `src/keymap.h`, `src/zz_keymap.cpp` – keyboard mapping parsing and settings I/O
- `src/gles.cpp`, `src/pvrtc.cpp` – Win32/WGL window, GLES-on-OpenGL 3.3, EAGL, PVRTC decoding
- `src/plist.*` – minimal Info.plist reader
- `src/media.cpp` – CoreFoundation, MediaPlayer, AudioToolbox, and SystemConfiguration stubs
- `src/openal.cpp` – OpenAL 1.1 software mixer
- `src/zz_launcher.cpp` – GUI launcher
- `src/main.cpp` – entry point and argument parsing

Newer translation units are named `zz_*.cpp` on purpose so they build after the hot interpreter/GL files; MSVC lays out code roughly in object order, and keeping the hot files first keeps performance consistent.
