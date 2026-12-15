# libnfc-windows

Windows build and distribution project for upstream [nfc-tools/libnfc](https://github.com/nfc-tools/libnfc).

**Status: bootstrap / build integration in progress. This is not yet a validated Windows binary release.** Upstream already contains Windows-specific code and a CMake build; this repository makes that build reproducible, packages the original API and utilities, and validates transports. See [upstream README-Windows](https://github.com/nfc-tools/libnfc/blob/master/README-Windows.md).

## Goals

- Preserve the upstream libnfc C API and behavior; avoid an unnecessary rewrite.
- Build 32-bit and 64-bit Windows distributions.
- Support MSVC and MinGW-w64 where upstream and dependency support permit.
- Build upstream transports where supported: PN53x USB, ACR122 USB, PN532 UART, ACR122S and Arygon UART; validate PC/SC support separately.
- Package DLL, import library, public headers, utilities, examples, configuration and runtime dependencies.
- Publish reproducible CI artifacts and tagged releases.

## Source model

The complete upstream source is tracked as a Git submodule at `upstream/libnfc`. This preserves upstream history and licensing and makes the exact source revision explicit.

## Current limitations

- No release binaries are committed yet.
- Hardware support is not claimed as tested until exercised on physical readers.
- Windows USB access requires a compatible device driver. libusb-based transports do not automatically work with every vendor driver. Do not replace a working ACS PC/SC driver without understanding that this may change how other applications access the reader.
- Windows 10/11 is the first validation target. Windows 7 and earlier need separate compiler-runtime, driver-signing and dependency validation.
- I2C/SPI transports are upstream Linux-only and are not represented as Windows-supported.

## Quick start

1. Clone with submodules:

   ```powershell
   git clone --recurse-submodules https://github.com/rokals/libnfc-windows.git
   cd libnfc-windows
   ```

2. Install CMake, a C compiler toolchain and the Windows libusb-0.1 compatibility development package required by upstream's current `FindLIBUSB.cmake`.
3. Set `LIBUSB_WIN32_ROOT` to that package's root and run:

   ```powershell
   .\scripts\build-windows.ps1 -Architecture x64
   ```

See [compatibility notes](docs/COMPATIBILITY.md) and [upstream tracking](docs/UPSTREAM.md).

## License

This repository's build scripts and documentation are MIT-licensed. The upstream libnfc source remains under its upstream LGPL-3.0 license; retain its notices and consult the submodule's `COPYING`. Third-party dependencies retain their own licenses.
