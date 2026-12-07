# Android port plan — Nokia 3.4 (ARM64 / Android 12)

## Scope

This is a native Android port of the Xbox 360 static-recompilation runtime. It is
not an emulator wrapper and it is not a promise that the Nokia 3.4 can run the
finished game at full speed.

Target device: Nokia 3.4, Qualcomm Snapdragon 460 (Bengal), Adreno 610,
arm64-v8a, Android 12. The first Android milestone is a native ARM64 build
that can load the recompiled guest image and report diagnostics. A playable
renderer comes later.

## Verified starting point

- The Linux x86_64 toolchain build is available as the GitHub Actions artifact
  `wos-toolchain-linux-x86_64`. Those binaries are build-host tools, not an
  Android APK and not ARM64 runtime libraries.
- `WoSRecomp/main.cpp` already has a POSIX guest-memory path using
  `mmap`/`mprotect`, so the memory reservation design is not intrinsically
  Windows-only.
- `WoSRecomp/gpu/present.cpp` is currently a Win32 + D3D11 presenter.
- `WoSRecomp/CMakeLists.txt` currently builds a desktop executable and
  links D3D11/DXGI only on Windows.
- The generated guest C++ under `WoSRecompLib/ppc/` is ignored and is not
  included in GitHub. It is generated locally from the user's own
  `private/default.xex`.
- The host runtime has Windows-specific diagnostics and stack handling that
  must be isolated or replaced before an Android app target can link.

## Android work sequence

### A. Make the generated code ARM64-buildable

- Keep XenonRecomp and XenosRecomp as host tools (Linux x86_64 is fine).
- Generate the PPC C++ from the user's local XEX; never upload the XEX, game
  assets, or generated copyrighted game code to GitHub Actions.
- Compile the generated C++ for `arm64-v8a` with Android NDK Clang.
- Use SIMDe's ARM64 implementation for guest SIMD operations; do not force
  Sandy Bridge / x86 compiler flags on ARM.

### B. Split the host harness from the guest runtime

- Extract guest memory, PPC entry invocation, kernel shims, and diagnostics
  from the desktop `main.cpp` into a platform-neutral core.
- Keep Win32/D3D11 presenter and Windows-only diagnostics in the desktop
  target.
- Add an Android JNI entry point and lifecycle-safe native library target.
- Keep all game files in app-private storage and validate the XEX before boot.

### C. Android graphics backend

- Implement an Android presenter using Android NativeActivity or a Java/Kotlin
  Activity + JNI surface lifecycle.
- Use Vulkan as the first graphics API on Android; Adreno 610 supports Vulkan,
  but device-driver behavior and extensions must be checked at runtime.
- Preserve the existing guest front-buffer interface, then add Xenos PM4
  command processing, shader translation, texture tiling, EDRAM and resolve
  behavior. A surface that merely clears the screen is only a bring-up test,
  not a game renderer.

### D. Device validation

- Build `arm64-v8a` debug APK on GitHub Actions.
- Install and launch on the Nokia 3.4.
- Test guest memory reservation/commit, threads, filesystem, surface
  recreation, Vulkan device creation, then first guest frame.
- Profile memory and thermal behavior before attempting full gameplay.

## Current blocker / required local input

The GitHub repository intentionally excludes `private/default.xex` and
`WoSRecompLib/ppc/`. The checked-in config contains the XEX path, but a
recompile and Android game build cannot be performed in CI without the user's
local legally dumped game executable. Do not commit or upload that file.

## Build-system change already made

The runtime and generated-library CMake targets now select `-march=armv8-a`
for Android/ARM64 and retain the Sandy Bridge setting for x86 desktop builds.
This removes one known hard-coded x86 assumption; it does not by itself make
the Windows harness an Android application.
