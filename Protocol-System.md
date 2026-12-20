# Protocol System

A **Protocol Definition** is a named, saved configuration that tells InputBridge which data fields to send or receive, which transport to use (OSC or WebSocket), which direction data flows, and what OSC paths or WebSocket keys to use for each field.

Protocols are stored as individual JSON files in a `protocols/definitions/` folder (next to the executable, on Linux, in the XDG data directory) and are managed entirely through the **Protocols** section of the UI.

---

## Concepts

### Transport

Each protocol uses one of two transports:

| Transport | Description |
|---|---|
| **OSC** | UDP-based Open Sound Control messages |
| **WebSocket** | TCP-based JSON messages |

### Direction

| Direction | Description |
|---|---|
| **Output** | InputBridge **sends** data (e.g. axis values, button states) to a remote application |
| **Input** | InputBridge **receives** data (e.g. haptic commands) from a remote application |

A typical setup uses one Output protocol (to send controller data) and one Input protocol (to receive haptic feedback), though you can have as many as you like.

### Fields

Each protocol contains a list of **fields**. A field is a mapping from a logical data channel (such as `axis_steering`) to its wire representation (an OSC path like `/input/steering` or a WebSocket key like `steering`).

---

## The Protocol Editor

Open the Protocol Editor by clicking **Protocols** in the sidebar.

### Left Panel - Protocol List

Shows all saved protocols. Each entry displays:
- Transport badge: `[OSC]` or `[WS]`
- Direction arrow: `↑` (Output) or `↓` (Input)
- Protocol name

Right-click any entry for **Delete**, **Duplicate**, or **Export** options.

The left panel is resizable - drag the divider between the list and the editor to adjust the split.

### Right Panel - Protocol Editor

Select a protocol from the list to edit it. The editor is divided into three areas:

#### Protocol Settings

| Field | Description |
|---|---|
| **Name** | Display name (editable) |
| **Transport** | OSC or WebSocket (set at creation, shown read-only) |
| **Direction** | Output or Input (set at creation, shown read-only) |
| **Host** *(OSC Output)* | Destination IP address |
| **Send Port** *(OSC Output)* | UDP port to send data to |
| **Receive Port** *(OSC Input)* | UDP port to listen on |
| **Port** *(WebSocket)* | TCP port |

#### Field Selection

Below the settings, all available fields are shown grouped by category in collapsible tree nodes. Tick the checkbox next to a field to include it in this protocol.

When a field is enabled, an indented input appears below it:
- **OSC Path** - the OSC address string sent for this field (e.g. `/input/steering`)
- **WS Key** - the WebSocket JSON key for this field (e.g. `steering`)

Both default to the values from the field catalog but can be overridden per-protocol.

#### Search / Filter

An **Filter** text box above the field list performs a live case-insensitive search across field labels, categories, and IDs.

---

## Creating a Protocol

1. Click **+ New Protocol** in the toolbar.
2. Fill in Name, Transport, and Direction.
3. Optionally select a **Template** to pre-populate the fields (see [Templates](#templates)).
4. Click **Create**.
5. In the editor, tick the fields you want and adjust OSC paths or WS keys as needed.

Changes are saved automatically.

---

## Categories and Ordering

Fields are grouped into **categories**. Every list that shows fields (the editor, the Input page, the dropdowns, the preview, and what is sent) uses the same order: by category, then by field.

- **Order.** Shipped fields have a default order. Use the up and down arrows on a field row to move it inside its category, **A-Z** to sort a category by label, and **Category up** / **Category down** to move a category. Tick **Show order numbers** to see the numbers. Moving is switched off while the Filter box has text.
- **Categories.** **Create Category** adds one (it shows as "(empty)" until it has fields). **Rename Category** and **Merge Categories** work as named. **Delete Category** asks which category should receive its fields, so deleting a category never deletes fields. Names are unique without regard to case.
- **Order inside one protocol.** A field entry in a definition file may carry its own `order`, which replaces the catalog number for that protocol. There is no editor control for it, edit the file.

---

## Toolbar Actions

| Button | Action |
|---|---|
| **+ New Protocol** | Create a new empty protocol |
| **Save All** | Force-save all protocol definitions to disk |
| **Reload Fields** | Re-read the field catalog (`protocols/input_fields.json`) to pick up manual edits |
| **Import…** | Import a `.json` protocol file |
| **Export…** | Export the selected protocol to a `.json` file |
| **Undo / Redo** | Undo and redo changes in the editor: fields, categories, ordering, paths, keys, definitions and imports (`Ctrl+Z`, `Ctrl+Y`, `Cmd` on macOS). One history covers the whole editor and is cleared on a reload from disk. Templates, presets and backups are not covered |
| **Backups…** | Open the Backup Manager |

---

## Editing Fields and Adding Your Own

Every field row in the editor has an **Edit** button and a **Duplicate** button, custom fields also have a delete button. **Create Field** adds a new one. The same form is used for all three: label, category, type (analog or digital), OSC path and WebSocket key.

### Shipped fields

The field catalog that ships with InputBridge lives in `protocols/builtin_fields.json`. It is read-only reference data: an app update replaces it, so new defaults arrive without touching your changes. **Do not edit it.**

Press **Edit** on a shipped field to change it. The change is saved as an **override** in your own `protocols/input_fields.json`, and the row shows an `(override)` tag and a **Restore default** button. The field's id never changes, so protocol definitions and mapping profiles keep working. A field marked `[system]` (the haptic receive fields, which InputBridge dispatches by id) keeps its id and type: only its path and key can change, and it cannot be deleted.

If you change a field's **type** and a protocol or a mapping profile uses it, a **Change Field Type** window first lists what uses it, so you can re-check ranges, modes and thresholds afterwards.

### Custom fields

Custom fields are stored in `protocols/input_fields.json`. You can create them in the editor or write them by hand:

```json
{
  "output_fields": [
    {
      "id":       "my_custom_axis",
      "label":    "My Custom Axis",
      "category": "Custom",
      "type":     "analog",
      "oscPath":  "/custom/my_axis",
      "wsKey":    "my_custom_axis"
    },
    {
      "id":       "my_button",
      "label":    "My Button",
      "category": "Custom",
      "type":     "digital",
      "oscPath":  "/custom/my_button",
      "wsKey":    "my_button"
    }
  ],
  "input_fields": []
}
```

`output_fields` are fields InputBridge sends, `input_fields` are fields it receives (haptic commands). An override of a shipped field is a normal entry with the same `id` and `"override": true`, only the values you list replace the shipped ones. An entry that reuses a shipped id without `"override": true` is ignored.

| Property | Values | Description |
|---|---|---|
| `id` | unique string | Identifier used in mappings and definitions |
| `label` | string | Display name in the Protocol Editor |
| `category` | string | Group heading in the field list |
| `type` | `"analog"` or `"digital"` | Analog sends a float, digital sends a bool (0 or 1) |
| `oscPath` | `/path/string` | Default OSC address (can be overridden per protocol) |
| `wsKey` | string | Default WebSocket JSON key |
| `order` | number | Position inside the category (optional) |

`input_fields.json` may also hold `output_categories` and `input_categories`, lists of `{ "name": "Pinball", "order": 1 }`, which record categories you created (so an empty one stays) and any order you set.

After editing the file by hand, click **Reload Fields** or restart InputBridge.

### Missing fields

If a protocol definition refers to a field id that this build does not have (it was removed, renamed or lives in a catalog you do not have), the entry is kept and listed under **Missing fields** in the editor. **Remove** deletes it. Missing fields are not sent.

---

## Built-in Output Fields

The shipped catalog has 58 output fields. Fields marked *(d)* are digital, the others are analog.

| Category | Fields |
|---|---|
| **Analog Axes** | `axis_steering`, `axis_throttle`, `axis_clutch`, `axis_brake`, `axis_handbrake`, `axis_pitch`, `axis_roll`, `axis_collective` |
| **Digital: Vehicle** | `btn_gear_up`, `btn_gear_down`, `btn_neutral`, `btn_reverse`, `btn_gear_1` – `btn_gear_7`, `btn_drive_fwd`, `btn_drive_bwd`, `btn_drive_awd`, `btn_drive_4wd`, `btn_difflock_f`, `btn_difflock_b`, `unflip` |
| **Digital: Lights** | `btn_lights`, `btn_beam`, `btn_parking`, `btn_fog`, `btn_turn_left`, `btn_turn_right`, `btn_hazard` |
| **Digital: Other** | `btn_engine`, `btn_horn`, `btn_cam_switch`, `btn_landing_gear`, `btn_boost`, `btn_jump`, `btn_weapon_main`, `btn_weapon_sec`, `btn_reload`, `btn_flare`, `input_power_up`, `connection_established` |
| **Sensors: Gyroscope** | `sensor_gyro_x`, `sensor_gyro_y`, `sensor_gyro_z` |
| **Sensors: Accelerometer** | `sensor_accel_x`, `sensor_accel_y`, `sensor_accel_z` |
| **Sensors: Touchpad** | `sensor_touch_x`, `sensor_touch_y`, `sensor_touch_p`, `sensor_touch2_x`, `sensor_touch2_y`, `sensor_touch2_p`, `sensor_touch_active` *(d)* |

`connection_established` sends nothing on its own, a [constant output](Input-Mapping#constant-outputs) such as **Client seen** drives it.

---

## Built-in Input Fields (haptic / rumble)

These are the fields InputBridge **receives**. There are 28, in three categories.

| Category | Fields |
|---|---|
| **Haptic** | `haptic_rumble`, `haptic_constant`, `haptic_periodic`, `haptic_condition`, `haptic_gain`, `xbox_trigger` |
| **Adaptive Trigger** | `ds_trigger_<left\|right>_<effect>` for the effects `feedback`, `weapon`, `vibration`, `slope_feedback`, `multi_position_feedback`, `multi_position_vibration`, `bow`, `galloping`, `machine` and `off` (20 fields) |
| **Rumble** | `rumble_left`, `rumble_right` |

All the fields in the Haptic and Adaptive Trigger categories are `[system]` fields. On a haptic input field the editor shows the OSC type string and the argument names next to the path, so you can see the message layout you are listening for. The full command list is in the [OSC Reference](OSC-Reference#incoming-messages-remote-app--inputbridge) and in the **Command reference** on the Output page.

---

## Templates

A **Template** saves the full protocol configuration (name, transport, direction, and all field settings including custom OSC paths) as a reusable file. In this version presets and templates are the same thing.

- **Save as Template** saves the selected protocol to `protocols/templates/<name>.json`.
- The **Template** dropdown in the **New Protocol** window creates a protocol from any template, so you do not tick the fields one by one.
- Templates can also be imported with **Import…**, this recreates the protocol in full.

The `protocols/templates/` folder ships with these templates: **MPV OSC Car**, **MPV OSC Helicopter**, **MPV OSC Airplane**, **BackAlleyRacing WS** and **Resonite OSC Gamepad** (a send protocol with the gamepad, sensor and connection fields for Resonite).

---

## Protocol Definition File Format

Protocol definitions are stored in `protocols/definitions/`. Each file is a JSON object:

```json
{
    "id": "a1b2c3d4e5f60001",
    "name": "Sim Racing OSC Output",
    "transport": "osc",
    "direction": "output",
    "active": false,
    "osc": {
        "host": "127.0.0.1",
        "sendPort": 9066,
        "recvPort": 9068
    },
    "ws": { "port": 4269 },
    "fields": [
        { "fieldId": "axis_steering", "oscPath": "/input/steering", "wsKey": "steering", "enabled": true },
        { "fieldId": "axis_throttle", "oscPath": "/input/throttle", "wsKey": "throttle", "enabled": true },
        { "fieldId": "axis_brake",    "oscPath": "/input/brake",    "wsKey": "brake",    "enabled": true }
    ]
}
```

These files are managed by the Protocol Editor. You can hand-edit them, but running **Reload Fields** or restarting InputBridge is required to pick up changes made outside the UI.

---

## Import and Export

Protocol definitions can be shared between machines or users as `.json` files.

**Exporting:**
1. Select a protocol in the list.
2. Click **Export…** or right-click → **Export**.
3. Choose a destination path.

**Importing:**
1. Click **Import…** in the toolbar.
2. Navigate to the `.json` file.
3. InputBridge validates the file before applying it. Any structural errors or invalid field references are reported in a dialog. Warnings (e.g. unrecognised field IDs) are shown but do not block import.

You can also drag and drop a `.json` file directly onto the Protocol Editor window to import it.

---

## Undo / Redo

Undo with `Ctrl+Z`, redo with `Ctrl+Y` or `Ctrl+Shift+Z` (`Cmd` on macOS), or use the **Undo** and **Redo** buttons. 50 steps are kept. This covers edits in the Protocol Editor. Templates, presets and backups have no undo.

---

## Backup Manager

Before any destructive operation (delete, overwrite), InputBridge automatically creates a timestamped backup of the affected files in a `backups/` folder. The **Backups…** button in the toolbar opens the Backup Manager, which shows:

- Total backup storage used
- Buttons to clean old backups (keeps the 10 most recent per file) or clear all backups
