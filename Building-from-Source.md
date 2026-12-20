# Building from Source

InputBridge is built with CMake and requires a C++20-capable compiler. SDL3 is included as a submodule.

---

## Prerequisites

| Requirement | Minimum Version |
|---|---|
| CMake | 3.16 |
| C++ Compiler | GCC 10+, Clang 12+, MSVC 2022+ (any with C++20 support) |
| Git | Any recent version (needed for submodules) |

---

## Cloning the Repository

```bash
git clone --recursive https://github.com/marsmaantje/InputBridge.git
cd InputBridge
```

The `--recursive` flag fetches all submodules (SDL3, ImGui, liblo, uWebSockets, nlohmann/json, etc.) in one step. If you cloned without `--recursive`, run:

```bash
git submodule update --init --recursive
```

---

## CMake Options

| Option | Default | Description |
|---|---|---|
| `ENABLE_EXCLUSIVE_INPUT` | `ON` | Compile device-hide support (HidHide / evdev / IOKit) |
| `ENABLE_WEBSOCKETS` | `ON` | Include the WebSocket server (uWebSockets) |
| `ENABLE_OSC` | `ON` | Include the OSC server (liblo) |
| `BUILD_TESTS` | `OFF` | Build the Google Test suite |
| `ENABLE_COVERAGE` | `OFF` | Instrument the tests for code coverage (GCC or Clang, needs `BUILD_TESTS`) |
| `SDL_SHARED` | platform default | Build SDL3 as a shared library |
| `SDL_STATIC` | platform default | Build SDL3 as a static library |

For distribution builds, set `SDL_SHARED=OFF` and `SDL_STATIC=ON` to embed SDL3 into the executable.

---

## Windows

### Requirements

- Visual Studio 2022 (with the C++ workload) or the MSVC build tools
- CMake 3.16+ (bundled with Visual Studio or installable separately)
- Optional: [HidHide](https://github.com/nefarius/HidHide) installed at runtime for the device-hide feature

### Build

```powershell
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
cmake --install build --config Release --prefix package
```

The `package/bin/` directory will contain `InputBridge.exe` and all required DLLs.

#### OpenSSL

The WebSocket server requires OpenSSL. The CI workflow copies OpenSSL DLLs from `C:/Program Files/OpenSSL/bin/`. If you have OpenSSL installed elsewhere, adjust the path or add it to `PATH` before running the install step.

#### HidHide SDK

The build itself has **no HidHide SDK dependency**. Communication with HidHide uses only `setupapi`, `cfgmgr32`, and standard Win32 `DeviceIoControl` calls, all of which are available in any Windows SDK.

---

## Linux (Ubuntu / Debian)

### Dependencies

```bash
sudo apt-get update
sudo apt-get install -y \
  build-essential git cmake ninja-build \
  libx11-dev libxrandr-dev libxcursor-dev libxi-dev \
  libgl1-mesa-dev libwayland-dev libxkbcommon-dev \
  libudev-dev libasound2-dev libpulse-dev \
  libxss-dev libxext-dev libxfixes-dev libxinerama-dev libxxf86vm-dev \
  libdbus-1-dev libdrm-dev libgbm-dev \
  libusb-1.0-0-dev libsamplerate0-dev libdecor-0-dev libxtst-dev \
  libssl-dev zlib1g-dev libuv1-dev
```

### Build

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DSDL_SHARED=OFF -DSDL_STATIC=ON
cmake --build build
cmake --install build --prefix package
```

### AppImage

The CI workflow creates a portable AppImage using [linuxdeploy](https://github.com/linuxdeploy/linuxdeploy):

```bash
# After a successful build with DESTDIR=AppDir:
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr -DSDL_SHARED=OFF -DSDL_STATIC=ON
DESTDIR=AppDir cmake --build build --target install

wget https://github.com/linuxdeploy/linuxdeploy/releases/download/continuous/linuxdeploy-x86_64.AppImage
chmod +x linuxdeploy-x86_64.AppImage
APPIMAGE_EXTRACT_AND_RUN=1 STRIP=/bin/true ./linuxdeploy-x86_64.AppImage \
  --appdir build/AppDir \
  --executable build/AppDir/usr/bin/InputBridge \
  --icon-file resources/icons/inputbridge.svg \
  --desktop-file resources/org.inputbridge.InputBridge.desktop \
  --output appimage
```

### Flatpak

```bash
sudo apt-get install -y flatpak flatpak-builder
flatpak remote-add --user --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install --user -y org.freedesktop.Sdk//25.08 org.freedesktop.Platform//25.08

flatpak-builder --user --install-deps-from=flathub \
  --disable-rofiles-fuse --repo=repo --force-clean \
  build-dir org.inputbridge.InputBridge.yml

flatpak build-bundle repo InputBridge.flatpak org.inputbridge.InputBridge
```

---

## Fedora

### Dependencies

```bash
dnf install -y git gcc-c++ make cmake \
  libX11-devel libXrandr-devel libXcursor-devel libXi-devel \
  mesa-libGL-devel libxkbcommon-devel wayland-devel \
  systemd-devel alsa-lib-devel pulseaudio-libs-devel \
  libXScrnSaver-devel libXext-devel libXfixes-devel \
  libXinerama-devel libXxf86vm-devel dbus-devel \
  libdrm-devel mesa-libgbm-devel libusb1-devel \
  libsamplerate-devel libdecor-devel libXtst-devel \
  openssl-devel zlib-devel libuv-devel
```

### Build

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DSDL_SHARED=OFF -DSDL_STATIC=ON
cmake --build build
cmake --install build --prefix package
```

---

## Arch Linux

### Dependencies

```bash
pacman -Syu --noconfirm git base-devel cmake \
  libx11 libxrandr libxcursor libxi mesa libxkbcommon wayland \
  systemd-libs alsa-lib pulseaudio \
  libxss libxext libxfixes libxinerama libxxf86vm dbus libdrm \
  libusb libsamplerate libdecor libxtst \
  openssl zlib libuv
```

### Build

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DSDL_SHARED=OFF -DSDL_STATIC=ON
cmake --build build
cmake --install build --prefix package
```

---

## macOS

### Requirements

- Xcode Command Line Tools: `xcode-select --install`
- CMake (via Homebrew: `brew install cmake`)

### Build

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
cd build && cpack -C Release -G ZIP
```

The `.zip` archive in `build/` contains the macOS application bundle.

---

## ARM64

CI builds arm64 on native runners, so no cross-compiling is involved:

| Platform | Runner | Notes |
|---|---|---|
| Linux (tarballs, AppImage, Flatpak, Fedora) | `ubuntu-24.04-arm` | The AppImage step uses the `aarch64` linuxdeploy instead of `linuxdeploy-x86_64.AppImage` |
| Windows | `windows-11-arm` | Needs arm64 OpenSSL (vcpkg `openssl:arm64-windows`), the DLLs are named `-arm64` instead of `-x64` |
| macOS | `macos-15` | Apple Silicon only, built with `-DCMAKE_OSX_ARCHITECTURES=arm64` |

Arch Linux is x86_64 only, because there is no official arm64 Arch image. The unit tests also run on `ubuntu-24.04-arm`. On your own arm64 machine the normal build steps for your platform apply, and the AppImage command above needs `linuxdeploy-aarch64.AppImage`.

---

## Running the Tests

The test suite uses Google Test and is built when `BUILD_TESTS=ON`.

```bash
cmake -B build -G Ninja -DBUILD_TESTS=ON -DCMAKE_BUILD_TYPE=Debug
cmake --build build
cd build && ctest --output-on-failure --output-junit test-results.xml
```

Tests cover: OSC subchannel path parsing, haptic parser, DualSense trigger effects, preferences persistence, protocol data validation, protocol validator, undo/redo, result type, and backup manager.

### Code coverage

Coverage works with GCC and Clang and uses [gcovr](https://gcovr.com) (version 6 or newer). Install it with `pipx install gcovr` or your distro's package. A plain `pip install` fails on distributions that mark Python as externally managed, such as Arch and recent Debian and Ubuntu. Only the test targets are instrumented, so SDL and the other libraries under `lib/` are not.

```bash
cmake -B build -G Ninja -DBUILD_TESTS=ON -DENABLE_COVERAGE=ON -DCMAKE_BUILD_TYPE=Debug
cmake --build build
cmake --build build --target coverage
```

The `coverage` target runs `ctest` and then gcovr. If the tests already ran, `--target coverage-report` only writes the reports. Both write to `build/coverage/`:

| File | Use |
|---|---|
| `html/index.html` | Browsable report |
| `sonarqube.xml` | SonarQube generic coverage format (`sonar.coverageReportPaths`) |
| `cobertura.xml` | Cobertura format, read by sonar-cxx (`sonar.cxx.coverage.reportPaths`) |

Only files under `src/` are counted. Paths in the reports are relative to the repository root.

**VS Code:** run the task **Coverage: run tests and write reports** (Terminal > Run Task). It configures and builds in a separate `build-cov` directory, so your normal build is untouched, and writes the reports to `build-cov/coverage/`. **Coverage: open HTML report** opens `html/index.html`. With the recommended Coverage Gutters extension installed, use its Watch command to show covered lines in the editor.

**GitHub Actions:** the `run-tests` job runs the tests with coverage on every pull request, on every push to `main` or `master`, and on a manual run with `run_tests` set to `yes` or `only`. The Linux x64 run uploads `build/coverage` as the `coverage-report` artifact. Tag pushes build the release and do not run the tests.

Only files that the tests compile are in the report, which is a subset of `src/`.

### SonarQube

`sonar-project.properties` in the repository root is set up for a local SonarQube with the sonar-cxx plugin and reads `build/coverage/cobertura.xml`. After generating the reports, run `sonar-scanner` from the repository root. If you do not use sonar-cxx, comment out the `sonar.cxx.coverage.reportPaths` line and enable `sonar.coverageReportPaths=build/coverage/sonarqube.xml` instead. Use one of the two, not both.
