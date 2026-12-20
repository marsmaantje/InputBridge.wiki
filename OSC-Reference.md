# OSC Reference

InputBridge's OSC server operates on two UDP ports simultaneously:

| Direction | Default Port | Purpose |
|---|---|---|
| **Outgoing** (send) | `9066` | Controller axis, button, and sensor data sent to remote applications |
| **Incoming** (receive) | `9068` | Haptic commands received from remote applications |

All type tags use liblo notation: `i` = int32, `f` = float32. For duration arguments, send `-1` to play indefinitely (`SDL_HAPTIC_INFINITY`).

The complete haptic command list, with argument names, is in [Haptic Reference](https://github.com/marsmaantje/InputBridge/blob/main/docs/Haptic_Reference.md).

---

## Outgoing Messages (InputBridge → Remote App)

These messages are sent automatically at the configured update rate whenever a mapping profile with the OSC server enabled is active and connected.

The paths and values depend on the **Output Protocol** selected in the OSC Server panel. The defaults below are for the legacy mode (no protocol definition selected) and the standard field IDs.

### Wheel / Axis Telemetry

| Path | Type | Description |
|---|---|---|
| `/wheel/steer` | `f` | Steering axis (−1.0–1.0) |
| `/wheel/brake` | `f` | Brake axis (0.0–1.0) |
| `/wheel/throttle` | `f` | Throttle axis (0.0–1.0) |
| `/wheel/pitch` | `f` | Pitch axis (−1.0–1.0) |
| `/wheel/roll` | `f` | Roll axis (−1.0–1.0) |

### Button States

| Path | Type | Description |
|---|---|---|
| `/wheel/buttons/0` | `i` | Button group 0 (bitmask of buttons 0–31) |
| `/wheel/buttons/1` | `i` | Button group 1 (buttons 32–63) |
| `/wheel/buttons/2` | `i` | Button group 2 (buttons 64–95) |
| `/wheel/buttons/3` | `i` | Button group 3 (buttons 96–127) |

> When a Protocol Definition is active, each enabled field is sent on its configured OSC path rather than the defaults above.

### Sensor Output Paths (Protocol Fields)

When a protocol includes sensor fields, they are sent on the paths configured in the protocol definition. The built-in default paths are:

#### Gyroscope

| Field ID | Default OSC Path | Type | Description |
|---|---|---|---|
| `sensor_gyro_x` | `/sensor/gyro/x` | `f` | Main gyro pitch rate (−1…1) |
| `sensor_gyro_y` | `/sensor/gyro/y` | `f` | Main gyro yaw rate (−1…1) |
| `sensor_gyro_z` | `/sensor/gyro/z` | `f` | Main gyro roll rate (−1…1) |

#### Accelerometer

| Field ID | Default OSC Path | Type | Description |
|---|---|---|---|
| `sensor_accel_x` | `/sensor/accel/x` | `f` | Lateral acceleration (−1…1) |
| `sensor_accel_y` | `/sensor/accel/y` | `f` | Vertical acceleration (−1…1) |
| `sensor_accel_z` | `/sensor/accel/z` | `f` | Fore/aft acceleration (−1…1) |

#### Touchpad

| Field ID | Default OSC Path | Type | Description |
|---|---|---|---|
| `sensor_touch_x` | `/sensor/touch/x` | `f` | Primary finger X, centered (−1…1, 0 = no finger) |
| `sensor_touch_y` | `/sensor/touch/y` | `f` | Primary finger Y, centered (−1…1, 0 = no finger) |
| `sensor_touch_p` | `/sensor/touch/pressure` | `f` | Primary finger pressure (0…1) |
| `sensor_touch2_x` | `/sensor/touch2/x` | `f` | Second finger X (or Steam left pad) |
| `sensor_touch2_y` | `/sensor/touch2/y` | `f` | Second finger Y |
| `sensor_touch2_p` | `/sensor/touch2/pressure` | `f` | Second finger pressure |
| `sensor_touch_active` | `/sensor/touch/active` | `i` | 1 when any finger is detected, 0 otherwise |

#### Battery

Battery fields are mappable protocol output fields (not automatically broadcast). Add them to your protocol definition to stream them.

| Field ID | Default OSC Path | Type | Description |
|---|---|---|---|
| `sensor_battery_level` | `/device/<n>/battery/level` | `i` | Charge percentage (0–100) |
| `sensor_battery_charging` | `/device/<n>/battery/charging` | `i` | 1 if charging/charged, 0 otherwise |
| `sensor_battery_level_l` | `/device/<n>/battery/level_l` | `i` | Left Joy-Con charge % (paired Joy-Con only) |
| `sensor_battery_charging_l` | `/device/<n>/battery/charging_l` | `i` | Left Joy-Con charging state |

> `<n>` is the device index in the connected device list (0-based).

---

## Incoming Messages (Remote App → InputBridge)

InputBridge listens on the receive port for haptic commands. The paths below are the **defaults**, each one can be changed per field in the [Protocol Editor](Protocol-System). The same list, with the exact type strings, is in the app on the **Output** page under **Command reference**, which also has a **Copy** button for an example message. The repository file `docs/Haptic_Reference.md` is generated from the same table.

**Device id.** The first argument of every command is a **virtual device id**, not an SDL id. It is the number of a haptic target set up on the **Output** page, and one id can point at several devices. A message for an id with no target does nothing, Diagnostics shows it as inactive.

**Which paths are active.** With no Input protocol selected, every default path below is active. With an Input protocol selected, a field listed in it uses that protocol's path and is active only when ticked, a field the protocol does not list keeps its default path. A path must arrive with the exact type string shown (OSC type tags such as `iiffi`), the same path with another layout is not delivered to the effect. The subchannel paths further down are always active.

Use **Diagnostics → OSC receive** to see what arrives and whether InputBridge counts it as active (green), known but inactive (orange) or unknown (red).

---

### Rumble

Triggers low- and high-frequency motor vibration on gamepads and rumble-capable devices.

| Path | Types | Arguments |
|---|---|---|
| `/haptic/rumble` | `iiffi` | deviceId, slot, low_freq (0.0–1.0), high_freq (0.0–1.0), duration_ms |

```
# Example: slot 0, low=0.8, high=0.2, 500 ms
/haptic/rumble  i:1 i:0 f:0.8 f:0.2 i:500
```

---

### Constant Force

Applies a steady directional force on steering wheels and flight sticks.

| Path | Types | Arguments |
|---|---|---|
| `/haptic/constant` | `iifi` | deviceId, slot, strength (−1.0–1.0), duration_ms |

```
# Example: slot 0, strength=0.5, 1 second
/haptic/constant  i:1 i:0 f:0.5 i:1000
```

---

### Periodic Effect

Applies a repeating waveform effect (engine vibration, road texture, rumble strips, etc.).

| Path | Types | Arguments |
|---|---|---|
| `/haptic/periodic` | `iiififfii` | deviceId, slot, wave_type, strength (0.0–1.0), period (ms), magnitude (0.0–1.0), offset (−1.0–1.0), phase (0–36000), duration_ms |

**Wave Types:**

| Value | Name | Description |
|---|---|---|
| `0` | Sine *(default)* | Smooth sinusoidal oscillation |
| `1` | Square | Instant switch between high and low |
| `2` | Triangle | Linear ramp up, linear ramp down |
| `3` | Sawtooth Up | Gradual rise, instant drop |
| `4` | Sawtooth Down | Instant rise, gradual drop |

A value outside `0`–`4` is treated as Sine.

```
# Triangle wave, slot 0, period=150 ms, 2 seconds
/haptic/periodic  i:1 i:0 i:2 f:1.0 i:150 f:0.5 f:0.0 i:0 i:2000
```

> **Legacy format:** The 8-argument form `iififfii` (the same message without `wave_type`) is still accepted and always plays a Sine wave.

---

### Condition Effect

Position-dependent force. On flight sticks the effect is applied on both pitch and roll axes simultaneously.

| Path | Types | Arguments |
|---|---|---|
| `/haptic/condition` | `iiiffffffi` | deviceId, slot, condition_type, right_sat, left_sat, right_coeff, left_coeff, deadband, center, duration_ms |

**Condition Types:**

| Value | Name | Description |
|---|---|---|
| `0` | Spring | Restoring force toward centre |
| `1` | Damper | Resistance proportional to velocity |
| `2` | Inertia | Resistance proportional to acceleration |
| `3` | Friction | Constant resistance independent of speed |

**Parameter ranges:** `right_sat` / `left_sat` - 0.0–1.0 · `right_coeff` / `left_coeff` - −1.0–1.0 · `deadband` - 0.0–1.0 · `center` - −1.0–1.0

```
# Spring, slot 0, full saturation, moderate coefficients, 10% deadband, infinite
/haptic/condition  i:1 i:0 i:0 f:1.0 f:1.0 f:0.5 f:0.5 f:0.1 f:0.0 i:-1
```

---

### Global Gain

Sets the overall haptic output gain for a device (0–100). A gain of `100` is full strength, `0` silences all effects.

| Path | Types | Arguments |
|---|---|---|
| `/haptic/gain` | `ii` | deviceId, gain (0–100) |

```
# Set device 1 to 80% gain
/haptic/gain  i:1 i:80
```

---

## Subchannel Paths (Slot-in-Path)

Some OSC hosts - notably **Resonite** - allow only one message per frame to a given OSC address. If you need to address multiple independent effect slots (e.g. slot 0 and slot 1 for a rumble), the standard paths would collide and only the last one per frame would be processed.

**Subchannel paths** solve this by giving every slot its own path. The message itself is the same as for the fixed path: **the slot stays in the arguments and is the one that is used.** The slot in the path only makes the address different, so a host that drops repeated messages to one address still delivers both.

| Path | Types | Arguments |
|---|---|---|
| `/haptic/rumble/<slot>` | `iiffi` | deviceId, slot, low_freq, high_freq, duration_ms |
| `/haptic/constant/<slot>` | `iifi` | deviceId, slot, strength, duration_ms |
| `/haptic/periodic/<slot>` | `iiififfii` | deviceId, slot, wave_type, strength, period, magnitude, offset, phase, duration_ms |
| `/haptic/condition/<slot>` | `iiiffffffi` | deviceId, slot, condition_type, right_sat, left_sat, right_coeff, left_coeff, deadband, center, duration_ms |

`<slot>` is a non-negative whole number. Use the same number in the path and in the slot argument, if they differ, the argument wins. The legacy periodic layout without `wave_type` also works on `/haptic/periodic/<slot>`. The subchannel paths are fixed and do not change when you rename the fixed path in a protocol.

> `gain` has no subchannel variant because it is device-wide and has no slot dimension.

### Comparison

```
# Standard - only one message per path per Resonite frame:
/haptic/rumble  [1, 0, 0.8, 0.4, 500]   ← slot 0  ✓
/haptic/rumble  [1, 1, 0.2, 0.1, 250]   ← slot 1  ✗ dropped (same path)

# Subchannel - unique path per slot, both delivered:
/haptic/rumble/0  [1, 0, 0.8, 0.4, 500] ← slot 0  ✓
/haptic/rumble/1  [1, 1, 0.2, 0.1, 250] ← slot 1  ✓
```

---

## DualSense Adaptive Triggers

Controls the Sony DualSense (PS5) adaptive trigger mechanisms. All paths begin with `/haptic/dualsense/trigger/{side}/` where `{side}` is `left` or `right`.

### Feedback

Resistance starting at a given position along the trigger travel.

| Path | Types | Arguments |
|---|---|---|
| `/haptic/dualsense/trigger/{side}/feedback` | `iii` | deviceId, position (0–9), strength (0–8) |

```
# Right trigger, resistance from position 4, strength 6
/haptic/dualsense/trigger/right/feedback  i:1 i:4 i:6
```

### Weapon

A click or snap effect simulating a weapon trigger.

| Path | Types | Arguments |
|---|---|---|
| `/haptic/dualsense/trigger/{side}/weapon` | `iiii` | deviceId, start_position (2–7), end_position (0–8), strength (0–8) |

```
# Left trigger weapon click between positions 3 and 7, strength 8
/haptic/dualsense/trigger/left/weapon  i:1 i:3 i:7 i:8
```

### Vibration

Vibration effect at a specific trigger position.

| Path | Types | Arguments |
|---|---|---|
| `/haptic/dualsense/trigger/{side}/vibration` | `iiii` | deviceId, position (0–9), amplitude (0–8), frequency (0–255) |

```
# Right trigger, position 2, amplitude 5, frequency 120 Hz
/haptic/dualsense/trigger/right/vibration  i:1 i:2 i:5 i:120
```

### Slope Feedback

Resistance that ramps linearly between two positions, rather than switching on abruptly at one point like Feedback.

| Path | Types | Arguments |
|---|---|---|
| `/haptic/dualsense/trigger/{side}/slope_feedback` | `iiiii` | deviceId, start_position (0–8), end_position (0–9), start_strength (1–8), end_strength (1–8) |

```
# Left trigger, resistance ramping from strength 1 at position 0 to strength 8 at position 8
/haptic/dualsense/trigger/left/slope_feedback  i:1 i:0 i:8 i:1 i:8
```

### Multi-Position Feedback

Independent resistance strength at every one of the 10 trigger positions.

| Path | Types | Arguments |
|---|---|---|
| `/haptic/dualsense/trigger/{side}/multi_position_feedback` | `iiiiiiiiiii` | deviceId, strength_0 .. strength_9 (each 0–8) |

```
# Right trigger, resistance only at position 5 (strength 3), all other positions off
/haptic/dualsense/trigger/right/multi_position_feedback  i:1 i:0 i:0 i:0 i:0 i:0 i:3 i:0 i:0 i:0 i:0
```

### Multi-Position Vibration

Independent vibration amplitude at every one of the 10 trigger positions, sharing a single frequency.

| Path | Types | Arguments |
|---|---|---|
| `/haptic/dualsense/trigger/{side}/multi_position_vibration` | `iiiiiiiiiiii` | deviceId, frequency (0–255), amplitude_0 .. amplitude_9 (each 0–8) |

```
# Left trigger, 50 Hz vibration at position 4 only (amplitude 5)
/haptic/dualsense/trigger/left/multi_position_vibration  i:1 i:50 i:0 i:0 i:0 i:0 i:5 i:0 i:0 i:0 i:0 i:0
```

### Bow

A bow-and-arrow style tension-and-release effect between two positions.

| Path | Types | Arguments |
|---|---|---|
| `/haptic/dualsense/trigger/{side}/bow` | `iiiii` | deviceId, start_position (0–8), end_position (0–8), strength (0–8), snap_force (0–8) |

```
/haptic/dualsense/trigger/left/bow  i:1 i:0 i:8 i:5 i:8
```

### Galloping

A rhythmic "galloping" pulse pattern between two positions.

| Path | Types | Arguments |
|---|---|---|
| `/haptic/dualsense/trigger/{side}/galloping` | `iiiiii` | deviceId, start_position (0–9), end_position (0–9), first_foot (0–6), second_foot (0–7), frequency (0–255) |

```
/haptic/dualsense/trigger/right/galloping  i:1 i:0 i:9 i:2 i:7 i:3
```

### Machine

A dual-amplitude motor/machine-style vibration between two positions.

| Path | Types | Arguments |
|---|---|---|
| `/haptic/dualsense/trigger/{side}/machine` | `iiiiiii` | deviceId, start_position (0–9), end_position (0–9), amplitude_a (0–7), amplitude_b (0–7), frequency (0–255), period (0–2) |

```
/haptic/dualsense/trigger/left/machine  i:1 i:0 i:9 i:4 i:4 i:60 i:1
```

### Off

Disables all adaptive trigger effects on that side.

| Path | Types | Arguments |
|---|---|---|
| `/haptic/dualsense/trigger/{side}/off` | `i` | deviceId |

```
/haptic/dualsense/trigger/left/off  i:1
```

---

## Xbox Impulse Trigger

Controls the Xbox controller's rumble-motor-based impulse (trigger vibration) motors, one per trigger.

| Path | Types | Arguments |
|---|---|---|
| `/haptic/xbox/trigger` | `iiii` | deviceId, left_intensity (0–255), right_intensity (0–255), duration_ms |

```
# Left trigger motor at 80/255, right at 40/255, for 150ms
/haptic/xbox/trigger  i:1 i:80 i:40 i:150
```

---

## Port Configuration


Default ports can be changed in the **Network** section or are stored per mapping profile. If you change the ports while the server is running, restart it for the new ports to take effect.

| Port | Default | Change in |
|---|---|---|
| Send Port | `9066` | Network → OSC Server → Send Port |
| Receive Port | `9068` | Network → OSC Server → Receive Port |