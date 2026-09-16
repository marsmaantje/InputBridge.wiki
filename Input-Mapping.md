# Input Mapping

The **Input** section maps physical controller axes, buttons, and motion sensors to protocol output fields, manages named profiles, and stores the network server settings that belong to each profile.

---

## Mapping Profiles

A **Mapping Profile** is a named, saved bundle of:

- Axis-to-field assignments (which physical axis or sensor channel drives which output field)
- Button-to-analog mappings (buttons that drive analog fields to fixed values)
- Button-to-digital mappings (buttons that drive boolean fields)
- The selected output protocol (OSC and WebSocket independently)
- OSC server settings: send host, send port, receive port, output/input enable flags
- WebSocket server settings: port, output/input enable flags

All profiles are saved as JSON files in a `mappings/` folder (on Linux, in the XDG config directory). The last-used profile is restored automatically on the next launch. Existing profiles from older versions of InputBridge are migrated automatically on first launch.

### Profile Management

| Action | How |
|---|---|
| Create | Click **+ New** in the profile bar |
| Duplicate | Click **Duplicate** - creates a copy you can rename |
| Rename | Click **Rename**, type the new name, press Enter |
| Delete | Click **Delete** and confirm - removes the profile file |
| Switch | Select from the dropdown |

---

## Selecting an Output Protocol

Each profile stores the protocol it uses independently. The **Output Protocol** dropdown at the top of the Input section selects which [Protocol Definition](Protocol-System) drives the available fields.

Only fields that are **enabled** in the selected protocol appear in the mapping list.

The **View** toggle (OSC / WebSocket) switches the preview between showing OSC paths and WebSocket keys - it does not affect what is sent.

---

## UI Control Toggle

At the top of the Input section a toggle lets you filter the visible field categories to **Keyboard & Gamepad**, **Wheel**, or **Joystick** mode. This reduces visual clutter when working with a specific device type, without removing any mappings.

---

## Axis Mapping

For each enabled **analog** field in the selected protocol, a row appears in the mapping table.

### Assigning a Regular Axis

1. Click the **Source** cell for the field you want to map (or click the **...** button).
2. Move the physical axis on your controller.
3. InputBridge detects the axis with the greatest deflection from its starting position and assigns it.

If the wrong axis is detected, repeat the process while keeping other axes still.

### Assigning a Sensor or Touchpad Channel

Sensor fields (gyroscope, accelerometer, touchpad, battery) appear in the mapping table when the selected protocol includes fields from the **Sensors** categories. Assignment works the same way:

1. Click the **Source** cell.
2. Move the sensor - tilt the controller for gyro/accel, slide a finger on the touchpad, or vary battery state.
3. InputBridge detects the channel with the largest deviation from its baseline.

See [Sensor Fields](#sensor-fields) below for the full list of available sensor channels.

### Axis Options

| Option | Description |
|---|---|
| **Invert** | Negate the axis value (useful when a wheel's steering is reversed) |
| **Deadzone** | Values whose absolute value is below this threshold are clamped to zero (0.0–1.0, default 0.05) |
| **Range** | Output range mapping: **−1…1** (full bidirectional), **0…1** (pedal-style), **−1…0** (inverse pedal) |

### Clearing an Assignment

Click the assigned source label to re-enter listen mode, then press **Escape** or click **Clear** to remove the assignment.

---

## Button Mapping

Two types of button mapping are available.

### Button → Analog

Maps a button to an analog field. While the button is held, the field receives the **On Value**; when released it returns to zero (or **Off Value** if specified).

Common uses:
- Shift paddle → `axis_handbrake` at value `1.0`
- Boost button → custom analog field at value `1.0`

### Button → Digital

Maps a button to a boolean (digital) field. Four modes control how the press is interpreted:

| Mode | Behaviour |
|---|---|
| **Momentary** | Field is `true` while button is held, `false` when released |
| **Toggle** | Each press flips the field: `false` → `true` → `false` → … |
| **Set On** | Rising edge (press) sets the field to `true`; stays `true` until another mapping clears it |
| **Set Off** | Rising edge sets the field to `false` |

Toggle, Set On, and Set Off modes persist state between presses (state is stored in the profile's `digitalToggleStates` map). The state is reset when the profile is reloaded.

---

## Sensor Fields

When your output protocol includes fields from the **Sensors** categories, those fields appear in the axis mapping table alongside regular axes. The following sensor channels are available on supported devices:

### Gyroscope

| Channel | Description | Normalisation |
|---|---|---|
| Gyro X | Pitch rate | rad/s → −1…1 (±20 rad/s full scale) |
| Gyro Y | Yaw rate | rad/s → −1…1 |
| Gyro Z | Roll rate | rad/s → −1…1 |
| Gyro L – X/Y/Z | Left Joy-Con / left half gyro (Joy-Con pair, Steam Controller) | rad/s → −1…1 |
| Gyro R – X/Y/Z | Right Joy-Con / right half gyro | rad/s → −1…1 |

Use the **Manual Reset** button in the Sensors device tab to zero-calibrate the gyro baseline.

### Accelerometer

| Channel | Description | Normalisation |
|---|---|---|
| Accel X | Lateral acceleration | m/s² → −1…1 (±20 m/s² full scale; gravity ≈ 0.5 at rest) |
| Accel Y | Vertical acceleration | m/s² → −1…1 |
| Accel Z | Fore/aft acceleration | m/s² → −1…1 |
| Accel L – X/Y/Z | Left-side accelerometer (Joy-Con pair, Steam Controller) | m/s² → −1…1 |
| Accel R – X/Y/Z | Right-side accelerometer | m/s² → −1…1 |

### Touchpad

| Channel | Description | Range |
|---|---|---|
| Touch X | Primary finger X (centered) | −1…1 (left to right); 0 when no finger |
| Touch Y | Primary finger Y (centered) | −1…1 (top to bottom); 0 when no finger |
| Touch Pressure | Primary finger pressure | 0…1 |
| Touch 2 X/Y/Pressure | Second finger (or second pad on Steam Controller) | same as above |
| Touch Active | `true` when any finger is detected | boolean |

> **Auto-centering:** When no finger is on the touchpad, Touch X and Touch Y automatically return to 0.0 rather than holding their last position.

### Capacitive Touch (CapSense)

Available on Steam Controller. Each reports `true` while the surface is touched.

- Left Stick Touch
- Right Stick Touch
- Left Grip Touch
- Right Grip Touch

### Battery

| Channel | Description | Range |
|---|---|---|
| Battery Level | Charge percentage | 0…1 (maps 0–100% battery) |
| Battery Charging | Whether the device is currently charging | 0 or 1 |

For a connected Joy-Con **pair**, a separate **Battery Level L** channel reports the Left Joy-Con's battery independently. The combined device's battery level reflects the Right Joy-Con.

---

## Output Preview

The **Output Preview** panel at the bottom of the Input page shows a real-time readout of what is actually being sent:

```
Active Definition: My Racing Setup

[OSC Output]
  /input/steering   -0.2314
  /input/throttle    0.7812
  /sensor/gyro/x    -0.0421
  /battery/level     0.8700
```

**Only fields that have a device input assigned appear here.** Fields that exist in the protocol but have no axis or button mapped to them are excluded from both the preview and the actual network traffic.

If no fields are mapped, the preview shows `(No mapped fields - assign device inputs on this page)`.

---

## Per-Profile Server Settings

Each profile stores its own OSC and WebSocket server configuration. When you switch profiles, the server settings change to match. This lets you have, for example:

- A **VRChat** profile sending to port `9066` with one protocol
- A **Resonite** profile sending to port `9100` with a different protocol

Server settings are shown and editable in the **Input** section under the mapping content, or in the **Network** section.

---

## Haptic Targets

Each profile also stores a list of **Haptic Targets** - the mapping from protocol haptic fields to physical device IDs. This determines which device receives haptic commands that arrive via OSC or WebSocket. Haptic targets are managed in the **Output** section.

---

## Tips

**Testing without a controller:** Create a Virtual Device (Devices section → Virtual Devices → Add), then map its axes and buttons as normal. Use the **Simulate Inputs** tab on the virtual device to drive values.

**Multiple controllers:** Each axis source stores the SDL instance ID of the device it came from. If you have two wheels connected, each axis binding will correctly track which physical device it belongs to, even if one is unplugged and reconnected.

**Axis shows wrong range:** If a steering wheel reports its full range as 0–32767 rather than −32768–32767, try setting the **Range** option on that axis to `0…1` and re-mapping.

**Sensor noise / drift:** Use the **Deadzone** option on gyro/accel channels to suppress small idle sensor noise. A deadzone of 0.02–0.05 works well for most devices.

**Joy-Con split vs. combined sensors:** When a Left and Right Joy-Con are paired into a single combined device, InputBridge exposes both the main (combined) sensors and the individual L/R sensor channels. The UI hides the combined sensor section when split L/R sensors are detected - use the Gyro L/R and Accel L/R channels instead for per-Joy-Con motion data.