# User Interface

InputBridge uses a single-window layout with a **sidebar navigation** on the left and a **content area** on the right. The sidebar contains ten sections. Click any icon or label to switch sections.

```
┌─────────────────────────────────────────────────────────┐
│  🎮 Devices      │                                      │
│  🪪 Profiles     │                                      │
│  ⚙  Input        │                                      │
│  ⚡ Output        │         Content Area                 │
│  📡 Network      │                                      │
│  📄 Protocols    │                                      │
│  🔍 Diagnostics  │                                      │
│  🐛 Debug Log    │                                      │
│  ⚙  Settings     │                                      │
│  ℹ  About        │                                      │
└─────────────────────────────────────────────────────────┘
```

---

## Devices

The **Devices** section lists every physical controller SDL3 has detected. Devices appear and disappear automatically as they are plugged in or unplugged.

### Device Panel

Each device entry expands to show tabs depending on its capabilities:

| Tab | Contents | Shown for |
|---|---|---|
| **Raw Inputs** | Live axis and button state | All devices |
| **Haptic Test** | Manual test controls for rumble, constant force, periodic effects, and condition effects | Gamepads, flight sticks, steering wheels |
| **Sensors** | Live gyroscope, accelerometer, touchpad surface, and capacitive-touch indicators with bar graphs | Devices with any sensor capability (DualSense, Steam Controller, Joy-Con) |
| **Simulate Inputs** | Slider and button controls to drive the device's axes and buttons without touching physical hardware | All devices |

#### Sensors Tab

The **Sensors** tab appears automatically for any device that has at least one of: a gyroscope, an accelerometer, or a touchpad. It shows:

- **Gyroscope** - X/Y/Z rates (rad/s normalised to −1…1) with horizontal bar graphs
- **Accelerometer** - X/Y/Z axes (m/s² normalised to −1…1)
- **Split L/R sensors** (Joy-Con pairs, Steam Controller) - displayed as separate Gyro L/R and Accel L/R groups when the device exposes independent sensors
- **Touchpad** - 2D surface visualiser showing up to two finger positions and pressure bars, auto-centres to (0, 0) when no finger is detected
- **CapSense** - pill-shaped lit/unlit indicators for capacitive-touch inputs (left stick, right stick, left grip, right grip on Steam Controller)
- **Manual Reset** - button to zero-calibrate all gyro and accelerometer values

### Virtual Devices

At the top of the Devices section, the **Virtual Devices** panel lets you create simulated joysticks that appear in InputBridge's device list just like real hardware.

| Field | Description |
|---|---|
| **Type** | Gamepad, Steering Wheel, Flight Stick, or Generic |
| **Name** | Display name shown in the device list |
| **Add** | Creates the virtual device immediately |

Virtual devices are useful for testing protocols and mappings without a physical controller present. Use the **Simulate Inputs** tab on the virtual device to move its axes and press its buttons.

### Device Visibility (Hide from Other Applications)

Each device has a **Device Visibility** toggle. Enabling it prevents any other process from seeing input from that device. See [Device Visibility](Device-Visibility) for full details.

### Wii Remote & Balance Board

InputBridge talks to Wii Remotes, Wii Remote Plus units, and Wii Balance Boards directly over raw HID rather than relying on SDL's built-in Wii driver, which only exposes buttons, accelerometer, and rumble. This gives access to the IR camera, Nunchuk, Classic Controller (and Classic Controller Pro), and full Balance Board weight sensing.

Pair the device the normal way your OS pairs Bluetooth devices first: hold the **1** and **2** buttons together (or the red sync button under the battery cover) to put the Wii Remote into discovery mode, then pair it like any other Bluetooth device. A dedicated in-app pairing flow exists in the codebase but isn't wired into the UI in this version, so OS-level pairing is the supported path for now.

Once paired, a connected Wii Remote or Balance Board appears in the Devices section as its own entry, labelled **Wii Remote** or **Wii Balance Board**, with three tabs:

| Tab | Contents |
|---|---|
| **Raw Inputs** | Live buttons, accelerometer, IR camera panel (basic/extended/full mode), and whichever extension (Nunchuk, Classic Controller, Balance Board) is currently attached |
| **Haptic Test** | A **Rumble Strength** slider (the motor is on/off only in hardware, strength is approximated with software PWM) and a speaker test - pick 4-bit ADPCM or 8-bit PCM, set volume, and click **Test Speaker** to hear a beep. Not shown for Balance Boards, which have no haptic feedback |
| **Settings** | **Player LED** (1-4) and **IR Camera Mode** (Basic X/Y only, Extended adds dot size, Full adds bounding box and intensity - Extended and Full both trade away Nunchuk/Classic Controller/Guitar data while active). Balance Boards get a **Tare / Zero** button instead, to remove a fixed offset from an uneven surface |

Separately, each Wii Remote or Balance Board also shows up as a regular entry in the main device list, since that's the copy whose axes and buttons you actually map in the [Input](#input) section, same as any other controller. Its buttons, accelerometer, IR dot positions, extension axes, and (for Balance Boards) per-corner weight and center of gravity are all ordinary mappable axes and buttons, with a read-only **Wiimote** tab showing the current values for reference.

> **Linux permissions:** if a Wii Remote or Balance Board doesn't show up or fails to open, InputBridge can fix the underlying hidraw permissions for you. Look for a **Fix permissions** prompt near the sidebar, or run it manually from **Settings** - it runs the bundled udev rules script through a polkit prompt, so no terminal is required.

---



## Profiles

The **Profiles** page is where mapping profiles are created, renamed, deleted, imported and exported. **Export...** has a **Make portable** option. Below the profile controls are **Auto-map to compatible devices** for the active profile and **Devices in this profile**, which shows how each saved device was matched, with **Use device**, **Re-point...** and a **Portable** checkbox, see [Sharing a Mapping](Input-Mapping#sharing-a-mapping). The page also has the Undo and Redo buttons, so **Auto-map** can be undone here.

---

## Input

The **Input** section is where you map physical controller axes, buttons, and sensors to protocol output fields. It also hosts the mapping profile manager and the OSC/WebSocket server configuration for the active profile.

### Profile Bar

The **Active Profile** dropdown is pinned at the top of every page and switches profiles. Creating, renaming, deleting, importing and exporting are on the **Profiles** page. See [Input Mapping](Input-Mapping#profile-management).

Profiles are saved as JSON files in a `mappings/` folder (on Linux, in the XDG data directory). The last-used profile is restored on launch.

An **Input names** dropdown at the top of the page switches how inputs are named (Icon, Mapping name or SDL name), see [Input Names and Icons](Input-Mapping#input-names-and-icons).

### Protocol Selection

Each profile stores its own protocol selection. Two dropdowns appear at the top of the mapping content:

- **Output Protocol** - the protocol definition used to determine which fields are available to map and how they are sent
- **View** - toggle between the OSC and WebSocket perspective (affects which paths/keys are shown in the preview)

### Axis Mapping

For each enabled **analog** field in the selected output protocol, a row appears showing:

| Column | Description |
|---|---|
| **Field** | The protocol field label (e.g. Steering / Yaw, Gyro X) |
| **Source** | The currently assigned device axis or sensor channel, or `None` |
| **Invert** | Checkbox to negate the axis value |
| **Deadzone** | Float threshold below which the axis reads as zero |
| **Range** | Output range: -1..1, 0..1, -1..0, 0..-1, 1..-1, +half, -half, or Custom with a Min and Max (see [Input Mapping](Input-Mapping#axis-options)) |

Click the **Source** cell and move a physical axis or sensor to assign it. For sensor fields (gyro, accel, touchpad, battery), InputBridge detects the channel with the largest change from its baseline value at listen-start.

### Button Mapping

**Button → Analog** mappings let a button drive an analog field to a fixed value when held.

**Button → Digital** mappings drive boolean fields. Four modes are available:

| Mode | Behaviour |
|---|---|
| **Momentary** | Field is `true` while button is held |
| **Toggle** | Each press flips the field between `true` and `false` |
| **Set On** | Rising edge sets the field to `true` |
| **Set Off** | Rising edge sets the field to `false` |

### More Mapping Sections

Below the axis and button tables the Input page has further sections, described in [Input Mapping](Input-Mapping):

- **Analog to Digital Mappings** - drive a boolean field when an axis crosses a threshold
- **Channel Mixes** - add several axes, each with a weight, into one analog field
- **Constant Outputs** - send a fixed value or a live server/client flag for a field with no input

Undo and Redo buttons (and `Ctrl+Z`, `Ctrl+Y`) are on this page too.

### UI Control Toggle

A control toggle at the top of the Input section lets you switch the displayed mapping categories between **Keyboard & Gamepad**, **Wheel**, and **Joystick** to reduce visual noise when working with a specific device type.

---

## Output

The **Output** section controls the OutputMapper, which handles dispatching haptic commands received from the network to the appropriate physical device. It shows the active haptic targets and lets you associate protocol haptic fields with specific devices. A saved device that is not connected shows as `Not found`. 

Under the targets table, the **Command reference** lists every haptic command: its OSC path, type string and argument names, the WebSocket `effect` name, the port InputBridge listens on and the virtual ids you have set up. **Copy** puts an example message for the selected command on the clipboard. The commands are described in the [OSC Reference](OSC-Reference) and [WebSocket Reference](WebSocket-Reference).

---

## Network

The **Network** section is the control centre for both server transports. It shows live status, start/stop controls, log output, and rate statistics.

### OSC Server Panel

| Control | Description |
|---|---|
| **Send Host** | IP address to send outgoing OSC messages to |
| **Send Port** | UDP port for outgoing data (default `9066`) |
| **Receive Port** | UDP port InputBridge listens on for haptic commands (default `9068`) |
| **Output Protocol** | Protocol definition used to determine what fields are sent and which paths to use |
| **Input Protocol** | Protocol definition used to match incoming OSC paths to haptic handlers |
| **Output Enabled** | Toggle sending output data |
| **Input Enabled** | Toggle receiving haptic commands |
| **Start / Stop OSC** | Start or stop the server |

The **Log** child window shows timestamped entries for every received message, server events, and timeout notifications. Invalid OSC paths (paths that don't match any known handler) are shown in **red**.

The **Known Clients** section lists the IP:port of every source that has sent at least one message this session.

### WebSocket Server Panel

| Control | Description |
|---|---|
| **Port** | TCP port for the WebSocket server (default `4269`) |
| **Output Protocol** | Protocol definition used for outgoing field data |
| **Input Protocol** | Protocol definition for parsing incoming haptic JSON |
| **Output Enabled** | Toggle sending output data |
| **Input Enabled** | Toggle receiving haptic commands |
| **Start / Stop** | Start or stop the server |

The log behaves identically to the OSC log, including red-tinted lines for unrecognised messages.

### Update Rate

At the top of the Network section, the **Update Rate** panel shows:

- **Messages/sec** - the current outgoing message rate
- **Target Rate (Hz)** - the target update rate, set here (shown when Dynamic Rate is off)
- **Dynamic Rate** - when enabled, messages are only sent when values change or every 500 ms (reduces bandwidth)

---

## Protocols

The **Protocols** section contains the full Protocol Editor. See [Protocol System](Protocol-System) for a complete description of how to create and manage protocols.

The left panel (resizable by dragging the divider) lists all defined protocols. The right panel shows the editor for the selected protocol.

---

## Diagnostics

The **Diagnostics** page shows what InputBridge sent and what reached it, as a table with one row per client and path. Values update in place instead of scrolling.

| Tab | Shows |
|---|---|
| **OSC send** | Messages InputBridge sent, per destination |
| **OSC receive** | Messages that arrived on the receive port, per sender |
| **WebSocket send** | Data broadcast to connected clients |
| **WebSocket receive** | Messages from connected clients |

Columns include the path, **Types** (the data type of the value), **Value**, **Rate**, **Changes**, **Last** change and a **Graph** of recent values. On the two receive tabs a **State** column and the row colour show how InputBridge treats the message:

| Colour | State | Meaning |
|---|---|---|
| Green | active | A field or haptic command in the active protocol handles it |
| Orange | inactive | It is known but not acting: the field is disabled or only an output path, or a haptic command has no target for that virtual id |
| Red | unknown | Nothing in InputBridge has a field, command or key with this name |

Every row has a text badge and a tooltip with the reason. Click a row for details, with **Copy path** and **Copy test message**.

The toolbar has **Capture**, **Pause**, **Clear**, **Copy table**, **Save to file** (`network_debug.txt` in the data folder), a **Filter by client or path** box, **Changing only**, a **Sort** choice (first seen, name or last change), **Unknown only** (receive tabs) and **Side by side**, which shows send and receive together. Capture is off by default and records only while the page is open, unless **Keep capturing when this page is closed** is ticked. At most 2000 rows and 64 clients are kept.

The page shows what InputBridge handed to the network and what reached it. It cannot show what the other side received: a lost UDP packet is invisible, and a sender behind a relay appears as the relay.

---

## Settings

The **Settings** section controls application-wide preferences. It is grouped under headings.

### Appearance

| Setting | Description |
|---|---|
| **Theme** | Select a built-in or custom colour theme (**Refresh** rescans the themes folder) |
| **UI Scale** | Overall scale factor for the entire interface (0.5-3.0). Use `+` / `-` buttons |
| **Font Scale** | Scale only the text size independently of the UI scale |
| **Scale with Window** | Automatically adjust UI scale when the window is resized |
| **Reset UI** | Return the UI scale (1.3) and font scale (1.0) to their defaults, turn off Scale with Window, and reset the window size and position |
| **Input Display** | How inputs are named: **Icon**, **Mapping name** or **SDL name** (see [Input Names and Icons](Input-Mapping#input-names-and-icons)) |
| **Slider Edit Buttons** | Show the pen button next to sliders, for typing a value |

### Window and tray

| Setting | Description |
|---|---|
| **Close to tray** | The close button hides the window to the system tray instead of quitting |
| **Start minimized** | Start hidden in the tray |
| **Notify when devices connect or disconnect** | Desktop notification when a controller, Wii Remote or 3Dconnexion device connects or disconnects. It only works while the tray icon exists (Close to tray or Start minimized is on). Linux and Windows only, macOS has no notification backend yet. It is on by default |

The tray menu has Show/Hide, switches for the OSC and WebSocket servers (shown as ☑ and ☐), a status line and Quit. The menu closes after each click, including on a server switch, because SDL's tray cannot keep a menu open. GNOME needs the AppIndicator extension. On Linux, notifications use the desktop's notification service (`gdbus`, with `notify-send` as a fallback). The Flatpak build is allowed to talk to it.

If the window was maximized or fullscreen when it was hidden, it comes back that way, and a normal window keeps its size and position.

### Devices and input

| Setting | Description |
|---|---|
| **Battery LED Indicator** | Use the gamepad's RGB LED to indicate battery level |
| **Battery Poll Interval (ms)** | How often the battery level is read (1000-60000 ms) |
| **3Dconnexion Device Support** | Enable SpaceMouse and other 3Dconnexion 6-DOF devices |
| **Disable Gamepad / Steering Wheel UI Navigation** | Stop controllers from moving the focus in InputBridge's own UI |
| **Disable Keyboard UI Navigation** | Stop the keyboard from moving the focus in the UI |

### Files and folders

One button each opens the **Config**, **Mapping Profiles**, **Protocols**, **Themes**, **Fonts** and **Backups** folder in your file manager. Hover a button to see the full path.

### Performance

Shows the average frame time and FPS, with **VSync** and **Framerate Limit**. The rate at which data is sent is not set here, it is the **Update Rate** on the Network page (see [Update Rate](#update-rate)).

### Troubleshooting (Linux)

**Install permission rule** and **Remove permission rule** manage the udev rule that lets InputBridge open a Wii Remote or Balance Board without root, which is needed when it is connected through a USB Bluetooth dongle. Both ask for authentication through `pkexec`. **Check for common issues** runs the Wii permission diagnostics. See [Device Visibility](Device-Visibility#permissions).

### Themes

Four built-in themes are included: **VRChat**, **Resonite**, **Cyberpunk 2077**, and **Cyberpunk NetTech**. Additional themes can be placed as `.json` files in a `themes/` folder and will appear in the dropdown automatically.

---

## About

The **About** section shows the application version, build information, and links to the project repository and documentation.

---

## Debug Log

The **Debug Log** section (new in 0.9.0) provides a live, scrollable view of SDL's internal log output, captured via the AppLog sink. It is useful for diagnosing device connection issues, sensor activation problems, and general application behaviour.

| Control | Description |
|---|---|
| **Level filter** | Minimum log level to display: Verbose, Debug, Info, Warn, Error, or Critical |
| **Clear** | Remove all current entries from the view |
| **Auto-scroll** | Automatically scrolls to the newest entry when new lines arrive |

All `SDL_Log*()` calls throughout InputBridge are captured here automatically.
