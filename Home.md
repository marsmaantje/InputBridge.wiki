# InputBridge Wiki

InputBridge is a cross-platform input device bridge that reads joystick, gamepad, steering wheel, and flight stick data and streams it over **OSC** and **WebSocket** to any receiving application. It also accepts haptic commands back from those applications to drive force feedback, adaptive triggers, and rumble effects on connected devices.

---

## Quick Navigation

| Page | Description |
|------|-------------|
| [Quick Start Guide](Quick-Start-Guide) | Get up and running in minutes |
| [User Interface](User-Interface) | Overview of every panel and section |
| [Input Mapping](Input-Mapping) | Profiles, axis mapping, button mapping, sensor mapping |
| [Protocol System](Protocol-System) | Creating and managing output/input protocols |
| [Network Servers](Network-Servers) | OSC and WebSocket server configuration |
| [OSC Reference](OSC-Reference) | All OSC paths, argument types, and examples |
| [WebSocket Reference](WebSocket-Reference) | JSON haptic message format reference |
| [Device Visibility](Device-Visibility) | Hiding devices from other applications |
| [Building from Source](Building-from-Source) | Compiler requirements and CMake options |

---

## Feature Overview

### Supported Devices

| Device Type | Input Features | Haptic Features |
|---|---|---|
| Generic Gamepad | Axes, buttons, gyro, accelerometer, touchpad | Rumble (low / high frequency motors) |
| Steam Controller (V1 & V2) | Axes, buttons, dual touchpads, gyro, accelerometer, capacitive grip/stick sensors | Touchpad haptics (raw HID), rumble |
| Nintendo Joy-Con (L/R pair) | Axes, buttons, independent L & R gyro and accelerometer | - |
| Sony DualSense (PS5) | Axes, buttons, touchpad (2-finger), gyro, accelerometer | 10 adaptive trigger effect types, rumble, LED control - USB & Bluetooth |
| Wii Remote / Remote Plus, Balance Board | Buttons, accelerometer, 4-point IR camera, Nunchuk & Classic Controller extension inputs, Balance Board per-sensor and total weight with center of gravity, battery | Rumble (device test panel only, not yet dispatched over OSC/WebSocket) |
| Xbox One / Series X\|S | Axes, buttons | Rumble + independent impulse trigger motors |
| Steering Wheel | Axes, buttons | Constant force, periodic effects, condition effects (Spring / Damper / Inertia / Friction) |
| Flight Stick / Throttle | Axes, buttons | Constant force, periodic, condition effects applied on both pitch and roll axes |

### Transport Protocols

- **OSC (Open Sound Control)** - UDP-based, low-latency, widely supported in VR applications such as VRChat, Resonite, and ChilloutVR.
- **WebSocket** - JSON-based, works in browser environments and game engines with WebSocket support.

### Key Features

- **Gyro, Accelerometer & Touchpad Mapping** - gyroscope rates, accelerometer values, touchpad position/pressure, and capacitive-touch inputs are fully mappable output fields, just like regular axes. Split L/R sensors on Joy-Con and Steam Controller are independently addressable.
- **Battery Level Output** - device battery percentage and charging state are available as mappable analog/digital sources, including separate Left Joy-Con battery for split pairs.
- **Wii Remote & Balance Board Support** - talks to Wii Remotes, Wii Remote Plus, Nunchuk, Classic Controller, and Balance Boards over raw HID instead of SDL's limited built-in Wii driver, exposing IR camera data, extension controller inputs, and full Balance Board weight sensing as regular mappable inputs. See [User Interface → Wii Remote & Balance Board](User-Interface#wii-remote--balance-board) for setup details.
- **Fully configurable Protocol System** - define exactly which fields to send, with custom OSC paths and WebSocket keys, via the built-in Protocol Editor.
- **Per-profile Input Mapping** - save multiple named profiles, each with independent axis, button, analog-to-digital and channel-mix mappings, server settings, and protocol selections.
- **Device Visibility** - hide a physical controller from all other applications while InputBridge continues to read it (HidHide on Windows, evdev grab on Linux, IOKit on macOS).
- **Virtual Devices** - create simulated joysticks to test protocols without real hardware.
- **Undo / Redo** - 50 steps for mapping profiles and protocol editing.
- **Portable Profiles** - share a mapping as one file, it binds to another controller of the same model or family, and **Re-point** previews every move before it is made.
- **Input Names** - show inputs as icons, mapping names or SDL names, with the other forms in the tooltip.
- **Editable Field Catalog** - edit any field, create and reorder categories, and reset shipped fields to their defaults.
- **Haptic Command Reference** - every haptic path, type string and argument in the app (Output page) and in the [OSC Reference](OSC-Reference).
- **Constant Outputs** - send fixed values or live connection flags.
- **Diagnostics** - live OSC and WebSocket traffic.
- **System Tray** - close to tray, with server switches.
- **Backup Manager** - automatic timestamped backups before every destructive operation.
- **Debug Log** - built-in SDL log viewer with level filtering and auto-scroll, accessible from the sidebar.
- **Built-in themes** - VRChat, Resonite, Cyberpunk 2077, and custom JSON themes.

---

## Architecture at a Glance

```
Physical Controller
        │
        ▼
  DeviceManager (SDL3)
        │
        ├── SensorReader (gyro / accel / touch / CapSense)
        │
        ▼
  InputMapper ──── MappingProfile
        │                │
        │           axis / button / sensor mappings
        ▼
  Protocol Field Values
        │
   ┌────┴────┐
   ▼         ▼
OSCServer  WebSocketServer
   │              │
   ▼              ▼
Remote App  Remote App
   │              │
   └────┬─────────┘
        ▼
  Haptic Commands
        │
        ▼
  OutputMapper → HapticDevice
```

Data flows **down**: physical inputs (including motion sensors and touchpads) are read by SDL3 and the SensorReader, mapped to protocol fields, and broadcast over the configured servers. Haptic commands flow **up**: incoming OSC or WebSocket messages are parsed and dispatched to the appropriate haptic device.
