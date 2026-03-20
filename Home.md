# InputBridge Wiki

InputBridge is a cross-platform input device bridge that reads joystick, gamepad, steering wheel, and flight stick data and streams it over **OSC** and **WebSocket** to any receiving application. It also accepts haptic commands back from those applications to drive force feedback, adaptive triggers, and rumble effects on connected devices.

---

## Quick Navigation

| Page | Description |
|------|-------------|
| [Quick Start Guide](Quick-Start-Guide) | Get up and running in minutes |
| [User Interface](User-Interface) | Overview of every panel and section |
| [Input Mapping](Input-Mapping) | Profiles, axis mapping, button mapping |
| [Protocol System](Protocol-System) | Creating and managing output/input protocols |
| [Network Servers](Network-Servers) | OSC and WebSocket server configuration |
| [OSC Reference](OSC-Reference) | All OSC paths, argument types, and examples |
| [WebSocket Reference](WebSocket-Reference) | JSON haptic message format reference |
| [Device Visibility](Device-Visibility) | Hiding devices from other applications |
| [Building from Source](Building-from-Source) | Compiler requirements and CMake options |

---

## Feature Overview

### Supported Devices

| Device Type | Haptic Features |
|---|---|
| Generic Gamepad | Rumble (low / high frequency motors) |
| Xbox One / Series X\|S | Rumble + independent impulse trigger motors |
| Sony DualSense (PS5) | 7 adaptive trigger effect types, rumble, LED control — USB & Bluetooth |
| Steering Wheel | Constant force, periodic effects, condition effects (Spring / Damper / Inertia / Friction) |
| Flight Stick / Throttle | Constant force, periodic, condition effects applied on both pitch and roll axes |
| Wiimote | Button and axis visualisation |

### Transport Protocols

- **OSC (Open Sound Control)** — UDP-based, low-latency, widely supported in VR applications such as VRChat, Resonite, and ChilloutVR.
- **WebSocket** — JSON-based, works in browser environments and game engines with WebSocket support.

### Key Features

- **Fully configurable Protocol System** — define exactly which fields to send, with custom OSC paths and WebSocket keys, via the built-in Protocol Editor.
- **Per-profile Input Mapping** — save multiple named profiles, each with independent axis and button mappings, server settings, and protocol selections.
- **Device Visibility** — hide a physical controller from all other applications while InputBridge continues to read it (HidHide on Windows, evdev grab on Linux, IOKit on macOS).
- **Virtual Devices** — create simulated joysticks to test protocols without real hardware.
- **Undo / Redo** — 50-step undo history for all protocol editing operations.
- **Backup Manager** — automatic timestamped backups before every destructive operation.
- **Built-in themes** — VRChat, Resonite, Cyberpunk 2077, and custom JSON themes.

---

## Architecture at a Glance

```
Physical Controller
        │
        ▼
  DeviceManager (SDL3)
        │
        ▼
  InputMapper ──── MappingProfile
        │                │
        │           axis / button mappings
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

Data flows **down**: physical inputs are read by SDL3, mapped to protocol fields, and broadcast over the configured servers. Haptic commands flow **up**: incoming OSC or WebSocket messages are parsed and dispatched to the appropriate haptic device.
