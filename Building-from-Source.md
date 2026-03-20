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
  --appdir build/AppDir --output appimage \
  --icon-file build/org.inputbridge.InputBridge.svg \
  --desktop-file build/org.inputbridge.InputBridge.desktop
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

## Running the Tests

The test suite uses Google Test and is built when `BUILD_TESTS=ON`.

```bash
cmake -B build -G Ninja -DBUILD_TESTS=ON -DCMAKE_BUILD_TYPE=Debug
cmake --build build
cd build && ctest --output-on-failure --output-junit test-results.xml
```

Tests cover: OSC subchannel path parsing, haptic parser, DualSense trigger effects, preferences persistence, protocol data validation, protocol validator, undo/redo, result type, and backup manager.

On Linux, add `-DCMAKE_CXX_FLAGS=--coverage -DCMAKE_C_FLAGS=--coverage` to the CMake configure step to enable code coverage. Generate the report after running tests:

```bash
lcov --capture --ignore-errors mismatch --rc geninfo_unexecuted_blocks=1 \
  --directory build --output-file coverage.info
lcov --remove coverage.info '/usr/*' '*/tests/*' '*/lib/*' \
  --output-file coverage.info
genhtml coverage.info --output-directory coverage-report
```
