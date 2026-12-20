# Input Mapping

The **Input** section maps physical controller axes, buttons, and motion sensors to protocol output fields, manages named profiles, and stores the network server settings that belong to each profile.

---

## Mapping Profiles

A **Mapping Profile** is a named, saved bundle of:

- Axis-to-field assignments (which physical axis or sensor channel drives which output field)
- Button-to-analog mappings (buttons that drive analog fields to fixed values)
- Button-to-digital mappings (buttons that drive boolean fields)
- Analog-to-digital mappings (an axis crossing a threshold drives a boolean field)
- Channel mixes (several axes added together into one analog field)
- Constant outputs (a fixed value or a live flag for a field that has no device input)
- Haptic targets (which device receives which haptic id)
- The devices the profile refers to, and whether the profile is portable
- The selected protocols (OSC and WebSocket, send and receive, independently)
- OSC server settings: send host, send port, receive port, output/input enable flags
- WebSocket server settings: port, output/input enable flags

All profiles are saved as JSON files in a `mappings/` folder (on Linux, in the XDG data directory, `~/.local/share/InputBridge/mappings/`). The last-used profile is restored automatically on the next launch. The example profiles that ship with InputBridge are copied into the folder at start if they are not there yet.

Profiles from older versions load unchanged. The first time 0.14.0 saves a profile that an older version wrote, it copies the original to `mappings/backups/<name>.pre-v3.json` first.

### Profile Management

Profiles are managed on the **Profiles** page.

| Action | How |
|---|---|
| Create | Type a name and click **Create New** |
| Rename | Type the new name and click **Rename** |
| Delete | Click **Delete** |
| Import / Export | **Import...** and **Export...** move a whole profile as one file (see [Sharing a Mapping](#sharing-a-mapping)) |
| Switch | Select from the **Active Profile** dropdown |
| Auto-map | **Auto-map to compatible devices** lets this profile use another device of the same model or family (off by default) |

### Input Names and Icons

Wherever an input is named (the Devices page, the Input page dropdowns, tooltips), InputBridge can show it in one of three styles. Change it with the **Input Display** setting in Settings, or with the **Input names** dropdown at the top of the Input page and above the device list on the Devices page. All three always agree.

| Style | Example (gamepad button) |
|---|---|
| **Icon** | The controller glyph for that button, in front of its name |
| **Mapping name** | `A`, `Left Stick X`, `D-Pad Up` |
| **SDL name** | `a`, `leftx`, `dpup` |

Hover an input to see the other two forms, the raw index (`B0`) and the fields it is mapped to in the active protocol. A plain joystick has no SDL names, so the SDL style shows `B0` and `Axis 0` for it. The compact numbered grid on the Devices page always keeps `B0`, the tooltip shows the SDL name. This only changes what you see: the stored button, axis and hat numbers never change.

### Sharing a Mapping

**Export...** writes the whole profile (every mapping, channel mix, constant, haptic target and server setting) to one `.json` file. **Make portable** is ticked by default. It marks the copy as portable and leaves out what belongs to your PC: the machine-specific hash in a Wii Remote device id, and the OSC send host (reset to `127.0.0.1`, ports are kept). **Import...** adds a profile from a file. If a profile with that name exists you choose **Replace it**, **Keep both** or Cancel.

A binding stores the id of the device it was made with. How an id is matched to a connected device:

| Result | Meaning | When |
|---|---|---|
| **matched exactly** | The same device id | Always |
| **matched by model** | Same vendor and product id, so a PS4 pad over USB or Bluetooth, on any PC | Portable profile or Auto-map |
| **matched by family** | Same family (PS4, PS5, Xbox, Switch), tried last | Portable profile or Auto-map |
| **not found** | Nothing matches, the binding sends nothing until the device is connected or re-pointed | |

Profiles made before 0.14.0 are not portable and only find the exact device.

**Devices in this profile** (on the Profiles page, under the profile controls) lists every device the profile refers to, with the match result, the connected device it uses and these actions:

- **Not found:** connect the device, or use **Re-point...** to move every binding of that device to another connected device. A binding to a missing device shows `Not found: <name>` in red in its device dropdown.
- **Re-point...** shows a preview first: a table with the output, the saved input, the same input **On new device**, a live **Value** and the **Result**. Move a stick or press a button on the new device to see which row reacts before you confirm. The numbers stay as saved, only the device changes. Rows that cannot be read (sensors, haptic targets, Wii Remote and 3Dconnexion devices) show `-`.
- **Matched by model or family:** buttons and axes are used exactly as saved, and the same model can number them differently on another system or driver. Check a few before relying on it.
- **Two identical pads:** the first one connected is used, **Use device** picks another. The choice is stored per device, so two identical pads cannot yet be bound to different entries.
- **Portable** checkbox: turns the model and family matching on or off for this profile.

The list opens by itself when something is not found or matched loosely, and its title turns red.

**What to tell your team when you share a mapping:** which controller model it was made for, whether it was USB or Bluetooth, and to open **Devices in this profile** after importing and check a few buttons.

Example profiles ship in `mappings/`. Four are portable profiles for the **Resonite OSC Gamepad** protocol (Xbox, Steam Controller, HID Guitar and Legacy Guitar, converted from 0.9.0), the protocol and a template of the same name ship with InputBridge.

### Undo and Redo

Undo with `Ctrl+Z`, redo with `Ctrl+Y` or `Ctrl+Shift+Z` (`Cmd` on macOS), or use the **Undo** and **Redo** buttons on the Profiles, Input and Output pages. The shortcuts work from anywhere, while you are typing in a text box, `Ctrl+Z` undoes the text instead. 50 steps are kept, and a slider drag counts as one step.

Undo covers mappings, channel mixes, constants, haptic targets, the selected protocols, re-pointing, device choices and **Auto-map**. It does not cover server host, port and on/off settings, application settings, creating, renaming, deleting and importing profiles, or templates, presets and backups. The history is cleared when you switch to another profile. A binding to a device that is unplugged is restored as unbound, with its device id kept, so it binds again when the device returns.

Profiles saved by 0.14.0 open in 0.13.0, but saving them there drops constant outputs, portable and Auto-map settings and device match data. A profile that uses the `0..-1` or `1..-1` range reads as `-1..1` in 0.13.0.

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
| **Range** | Output range mapping, see below |

**Range** presets:

| Preset | Output |
|---|---|
| **-1..1** | The full axis, unchanged |
| **0..1** | Pedal style: the axis minimum gives 0, the maximum gives 1 |
| **-1..0** | The axis minimum gives -1, the maximum gives 0 |
| **0..-1** | Reversed: the minimum gives 0, the maximum gives -1 |
| **1..-1** | The full axis, reversed |
| **+half (0..1)** | Only the positive half of the axis, the negative half reads 0 |
| **-half (0..1)** | Only the negative half, flipped to 0..1, the positive half reads 0 |
| **Custom...** | **Min** is the output at the axis minimum and **Max** the output at the axis maximum, between -1000 and 1000. A Min larger than Max inverts the axis and shows an `inverted` marker |

To invert an axis you can use **Invert**, a reversed preset (`0..-1`, `1..-1`) or a Custom range with Min larger than Max.

### Clearing an Assignment

Click the assigned source label to re-enter listen mode, then press **Escape** or click **Clear** to remove the assignment.

---

## Button Mapping

Two types of button mapping are available.

### Button → Analog

Maps a button to an analog field. While the button is held, the field receives the **On Value**, when released it returns to zero (or **Off Value** if specified).

Common uses:
- Shift paddle → `axis_handbrake` at value `1.0`
- Boost button → custom analog field at value `1.0`

### Button → Digital

Maps a button to a boolean (digital) field. Four modes control how the press is interpreted:

| Mode | Behaviour |
|---|---|
| **Momentary** | Field is `true` while button is held, `false` when released |
| **Toggle** | Each press flips the field: `false` → `true` → `false` → … |
| **Set On** | Rising edge (press) sets the field to `true`, stays `true` until another mapping clears it |
| **Set Off** | Rising edge sets the field to `false` |

Toggle, Set On, and Set Off modes persist state between presses (state is stored in the profile's `digitalToggleStates` map). The state is reset when the profile is reloaded.

---

### Analog → Digital

In **Analog to Digital Mappings**, click **Add Analog->Digital Mapping** to drive a boolean field from an axis or sensor. Pick the **Axis Source** (assigned by moving it, like an axis mapping) and the **Digital Field**, then set a **Threshold** in the source's output range. The field is active while the value is above the threshold, tick **Inv** to make it active while the value is below it. **Mode** works as for buttons: Momentary, Toggle, Set On or Set Off.

---

## Channel Mixes

A **channel mix** adds several analog sources into one analog output field, for example two pedal axes into one rudder output. In **Channel Mixes**, click **Add Channel Mix**, choose the analog field the mix writes to, then click **Add Source** for each axis. Every row has the source's device and axis and a **Weight** that is applied before the sources are summed: `1` passes the axis through, `-1` inverts it, `0` mutes it. Drag the weight for -2 to 2, or use the pen button (or Ctrl+Click) to type any value from -10 to 10. **Del** removes a source. **Clamp [-1..1]** limits the sum to that range. **Delete Mix** removes the whole mix.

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
| Accel X | Lateral acceleration | m/s² → −1…1 (±20 m/s² full scale, gravity ≈ 0.5 at rest) |
| Accel Y | Vertical acceleration | m/s² → −1…1 |
| Accel Z | Fore/aft acceleration | m/s² → −1…1 |
| Accel L – X/Y/Z | Left-side accelerometer (Joy-Con pair, Steam Controller) | m/s² → −1…1 |
| Accel R – X/Y/Z | Right-side accelerometer | m/s² → −1…1 |

### Touchpad

| Channel | Description | Range |
|---|---|---|
| Touch X | Primary finger X (centered) | −1…1 (left to right), 0 when no finger |
| Touch Y | Primary finger Y (centered) | −1…1 (top to bottom), 0 when no finger |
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

## Constant Outputs

A **constant** sends a fixed value for a field that has no device input. In **Constant Outputs**, click **Add Constant**, choose the target field (any analog or digital field of the active protocol) and enter the value: a number for an analog field, a checkbox for a digital one. Tick **System** to send a live flag instead of a value:

| Source | True while |
|---|---|
| **Server running** | The OSC or WebSocket server is listening. Each server sends `false` to its own clients just before it stops |
| **Client seen** | A client has been heard from recently (OSC) or is connected (WebSocket) |

A constant is the **base value** of its field. An axis, button, channel mix or analog-to-digital mapping for the same field overrides it, and the constant returns when that input is released. Constants are re-sent every 500 ms, so a host that starts later still receives them. A row is flagged `missing field` (the field is not in the active protocol), `duplicate` (an earlier row already targets the field and wins) or `overridden` (a device input is driving the field).

The **connection_established** digital field ships with InputBridge and is listed in the Resonite protocol. It sends nothing until a constant such as **Client seen** targets it. A protocol already saved on your machine is not updated automatically, tick the field in the [Protocol Editor](Protocol-System). The flags describe what InputBridge can see: UDP gives no proof that the receiver got a packet.

---

## Checking What Is Sent

Open the **Diagnostics** page. Its tabs show OSC and WebSocket traffic in each direction.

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

**Multiple controllers:** Each binding stores the device id of the controller it was made with, so two different controllers keep their own bindings, even if one is unplugged and reconnected. Two identical controllers share one device id, the first one connected is used and **Use device** picks another (see [Sharing a Mapping](#sharing-a-mapping)).

**Axis shows wrong range:** If a steering wheel reports its full range as 0–32767 rather than −32768–32767, try setting the **Range** option on that axis to `0…1` and re-mapping.

**Sensor noise / drift:** Use the **Deadzone** option on gyro/accel channels to suppress small idle sensor noise. A deadzone of 0.02–0.05 works well for most devices.

**Joy-Con split vs. combined sensors:** When a Left and Right Joy-Con are paired into a single combined device, InputBridge exposes both the main (combined) sensors and the individual L/R sensor channels. The UI hides the combined sensor section when split L/R sensors are detected - use the Gyro L/R and Accel L/R channels instead for per-Joy-Con motion data.