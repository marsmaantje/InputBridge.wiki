# Input Mapping

The **Input** section maps physical controller axes and buttons to protocol output fields, manages named profiles, and stores the network server settings that belong to each profile.

---

## Mapping Profiles

A **Mapping Profile** is a named, saved bundle of:

- Axis-to-field assignments (which physical axis drives which output field)
- Button-to-analog mappings (buttons that drive analog fields to fixed values)
- Button-to-digital mappings (buttons that drive boolean fields)
- The selected output protocol (OSC and WebSocket independently)
- OSC server settings: send host, send port, receive port, output/input enable flags
- WebSocket server settings: port, output/input enable flags

All profiles are saved as JSON files in a `mappings/` folder next to the executable. The last-used profile is restored automatically on the next launch.

### Profile Management

| Action | How |
|---|---|
| Create | Click **+ New** in the profile bar |
| Duplicate | Click **Duplicate** — creates a copy you can rename |
| Rename | Click **Rename**, type the new name, press Enter |
| Delete | Click **Delete** and confirm — removes the profile file |
| Switch | Select from the dropdown |

---

## Selecting an Output Protocol

Each profile stores the protocol it uses independently. The **Output Protocol** dropdown at the top of the Input section selects which [Protocol Definition](Protocol-System) drives the available fields.

Only fields that are **enabled** in the selected protocol appear in the mapping list.

The **View** toggle (OSC / WebSocket) switches the preview between showing OSC paths and WebSocket keys — it does not affect what is sent.

---

## Axis Mapping

For each enabled **analog** field in the selected protocol, a row appears in the mapping table.

### Assigning an Axis

1. Click the **Source** cell for the field you want to map (or click the **...** button).
2. Move the physical axis on your controller.
3. InputBridge detects the axis with the greatest deflection from its starting position and assigns it.

If the wrong axis is detected, repeat the process while keeping other axes still.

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

## Output Preview

The **Output Preview** panel at the bottom of the Input page shows a real-time readout of what is actually being sent:

```
Active Definition: My Racing Setup

[OSC Output]
  /input/steering  -0.2314
  /input/throttle   0.7812
  /input/brake      0.0000
```

**Only fields that have a device input assigned appear here.** Fields that exist in the protocol but have no axis or button mapped to them are excluded from both the preview and the actual network traffic.

If no fields are mapped, the preview shows `(No mapped fields — assign device inputs on this page)`.

---

## Per-Profile Server Settings

Each profile stores its own OSC and WebSocket server configuration. When you switch profiles, the server settings change to match. This lets you have, for example:

- A **VRChat** profile sending to port `9066` with one protocol
- A **Resonite** profile sending to port `9100` with a different protocol

Server settings are shown and editable in the **Input** section under the mapping content, or in the **Network** section.

---

## Haptic Targets

Each profile also stores a list of **Haptic Targets** — the mapping from protocol haptic fields to physical device IDs. This determines which device receives haptic commands that arrive via OSC or WebSocket. Haptic targets are managed in the **Output** section.

---

## Tips

**Testing without a controller:** Create a Virtual Device (Devices section → Virtual Devices → Add), then map its axes and buttons as normal. Use the **Simulate Inputs** tab on the virtual device to drive values.

**Multiple controllers:** Each axis source stores the SDL instance ID of the device it came from. If you have two wheels connected, each axis binding will correctly track which physical device it belongs to, even if one is unplugged and reconnected.

**Axis shows wrong range:** If a steering wheel reports its full range as 0–32767 rather than −32768–32767, try setting the **Range** option on that axis to `0…1` and re-mapping.
