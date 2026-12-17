# Protocol System

A **Protocol Definition** is a named, saved configuration that tells InputBridge which data fields to send or receive, which transport to use (OSC or WebSocket), which direction data flows, and what OSC paths or WebSocket keys to use for each field.

Protocols are stored as individual JSON files in a `protocols/definitions/` folder next to the executable and are managed entirely through the **Protocols** section of the UI.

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
3. Optionally select a **Preset** to pre-populate common fields.
4. Click **Create**.
5. In the editor, tick the fields you want and adjust OSC paths or WS keys as needed.

Changes are saved automatically.

---

## Categories and Ordering

Categories can be created, renamed, merged and deleted; deleting one moves its fields to a category you choose. Use the arrows or **A-Z** to order fields, and **Category up** / **Category down** for categories. Every field, shipped ones included, can be edited and reset to its default.

---

## Toolbar Actions

| Button | Action |
|---|---|
| **+ New Protocol** | Create a new empty protocol |
| **Save All** | Force-save all protocol definitions to disk |
| **Reload Fields** | Re-read `protocols/input_fields.json` to pick up any manual edits |
| **Import…** | Import a `.json` protocol file |
| **Export…** | Export the selected protocol to a `.json` file |
| **Undo / Redo** | Step through the 50-step undo history |
| **Backups…** | Open the Backup Manager |

---

## Custom Fields

You can add your own analog axes and digital buttons to the field catalog by editing `protocols/input_fields.json` in the `protocols/` folder next to the executable.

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
  ]
}
```

| Property | Values | Description |
|---|---|---|
| `id` | unique string | Identifier used in mappings and definitions |
| `label` | string | Display name in the Protocol Editor |
| `category` | string | Group heading in the field list |
| `type` | `"analog"` or `"digital"` | Analog sends a float; digital sends a bool (0 or 1) |
| `oscPath` | `/path/string` | Default OSC address (can be overridden per protocol) |
| `wsKey` | string | Default WebSocket JSON key |

After editing the file, click **Reload Fields** in the Protocol Editor toolbar or restart InputBridge.

Custom fields can also be deleted or renamed directly from the Protocol Editor UI.

---

## Built-in Output Fields

### Analog Axes

| ID | Label |
|---|---|
| `axis_steering` | Steering / Yaw |
| `axis_throttle` | Throttle |
| `axis_clutch` | Clutch |
| `axis_brake` | Brake |
| `axis_handbrake` | Handbrake |
| `axis_pitch` | Pitch |
| `axis_roll` | Roll |
| `axis_collective` | Collective |

### Digital - Vehicle

`btn_gear_up`, `btn_gear_down`, `btn_neutral`, `btn_reverse`, `btn_gear_1` – `btn_gear_6`, `btn_drive_fwd`, `btn_drive_bwd`, `btn_drive_awd`, `btn_drive_4wd`, `btn_difflock_f`, `btn_difflock_b`

### Digital - Lights

`btn_lights`, `btn_beam`, `btn_parking`, `btn_fog`, `btn_turn_left`, `btn_turn_right`, `btn_hazard`

### Digital - Other

`btn_horn`, `btn_cam_switch`, `btn_landing_gear`, `btn_boost`, `btn_jump`, `btn_weapon_main`, `btn_weapon_sec`, `btn_reload`

---

## Built-in Input Fields (haptic / rumble)

| ID | Label |
|---|---|
| `haptic_rumble` | Rumble |
| `haptic_constant` | Constant Force |
| `haptic_periodic` | Periodic Effect |
| `haptic_condition` | Condition Effect |
| `haptic_gain` | Global Gain |
| `rumble_left` | Rumble Left Motor |
| `rumble_right` | Rumble Right Motor |

---

## Presets

A **Preset** is a saved list of field IDs. Applying a preset to a new protocol ticks all those fields at once without you needing to select them individually.

- **Save as Preset** - saves the currently enabled fields of the selected protocol as a named preset.
- When creating a new protocol, the **Preset** dropdown lets you apply any saved preset immediately.
- Presets are stored inside the `protocols/` folder.

---

## Templates

A **Template** saves the full protocol configuration (name, transport, direction, and all field settings including custom OSC paths) as a reusable file.

- **Save as Template** - saves the selected protocol to `protocols/templates/<name>.json`.
- Templates can be imported via **Import…** and will recreate the protocol in full.

The `protocols/templates/` folder ships with two ready-made templates: **MPV OSC Car** and **MPV OSC Helicopter**.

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
