# User Interface

InputBridge uses a single-window layout with a **sidebar navigation** on the left and a **content area** on the right. The sidebar contains eight sections. Click any icon or label to switch sections.

```
┌─────────────────────────────────────────────────────────┐
│  🎮 Devices   │                                         │
│  ⚙  Input     │                                         │
│  ⚡ Output     │         Content Area                    │
│  📡 Network   │                                         │
│  📄 Protocols │                                         │
│  ⚙  Settings  │                                         │
│  ℹ  About     │                                         │
│  🐛 Debug Log │                                         │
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
- **Touchpad** - 2D surface visualiser showing up to two finger positions and pressure bars; auto-centres to (0, 0) when no finger is detected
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
| **Haptic Test** | A **Rumble Strength** slider (the motor is on/off only in hardware; strength is approximated with software PWM) and a speaker test - pick 4-bit ADPCM or 8-bit PCM, set volume, and click **Test Speaker** to hear a beep. Not shown for Balance Boards, which have no haptic feedback |
| **Settings** | **Player LED** (1-4) and **IR Camera Mode** (Basic X/Y only, Extended adds dot size, Full adds bounding box and intensity - Extended and Full both trade away Nunchuk/Classic Controller/Guitar data while active). Balance Boards get a **Tare / Zero** button instead, to remove a fixed offset from an uneven surface |

Separately, each Wii Remote or Balance Board also shows up as a regular entry in the main device list, since that's the copy whose axes and buttons you actually map in the [Input](#input) section, same as any other controller. Its buttons, accelerometer, IR dot positions, extension axes, and (for Balance Boards) per-corner weight and center of gravity are all ordinary mappable axes and buttons, with a read-only **Wiimote** tab showing the current values for reference.

> **Linux permissions:** if a Wii Remote or Balance Board doesn't show up or fails to open, InputBridge can fix the underlying hidraw permissions for you. Look for a **Fix permissions** prompt near the sidebar, or run it manually from **Settings** - it runs the bundled udev rules script through a polkit prompt, so no terminal is required.

---



## Input

The **Input** section is where you map physical controller axes, buttons, and sensors to protocol output fields. It also hosts the mapping profile manager and the OSC/WebSocket server configuration for the active profile.

### Profile Bar

The **Active Profile** dropdown at the top of the window switches profiles. Creating, renaming, deleting, importing and exporting are on the **Profiles** page. See [Input Mapping](Input-Mapping#profile-management).

Profiles are saved as JSON files in a `mappings/` folder (on Linux, in the XDG data directory). The last-used profile is restored on launch.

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
| **Range** | Output range: −1…1, 0…1, or −1…0 |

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

### Diagnostics

The **Diagnostics** page shows live OSC and WebSocket traffic, with a tab for each transport and direction. Filter it, pause it, or copy and save the capture.

### UI Control Toggle

A control toggle at the top of the Input section lets you switch the displayed mapping categories between **Keyboard & Gamepad**, **Wheel**, and **Joystick** to reduce visual noise when working with a specific device type.

---

## Output

The **Output** section controls the OutputMapper, which handles dispatching haptic commands received from the network to the appropriate physical device. It shows the active haptic targets and lets you associate protocol haptic fields with specific devices. A saved device that is not connected shows as `Not found`. The page also holds a haptic command reference.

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
- **Rate** - the target update rate in Hz (configurable in Settings)
- **Dynamic Rate** - when enabled, messages are only sent when values change or every 500 ms (reduces bandwidth)

---

## Protocols

The **Protocols** section contains the full Protocol Editor. See [Protocol System](Protocol-System) for a complete description of how to create and manage protocols.

The left panel (resizable by dragging the divider) lists all defined protocols. The right panel shows the editor for the selected protocol.

---

## Settings

The **Settings** section controls application-wide preferences.

| Setting | Description |
|---|---|
| **UI Scale** | Overall scale factor for the entire interface (0.5–3.0). Use `+` / `−` buttons or drag |
| **Font Scale** | Scale only the text size independently of the UI scale |
| **Scale with Window** | Automatically adjust UI scale when the window is resized |
| **Reset Scale** | Return both scale values to defaults (1.3 / 1.0) |
| **VSync** | Sync rendering to the monitor refresh rate |
| **Framerate Limit** | Cap the render loop (reduces CPU/GPU usage when VSync is off) |
| **Server Update Rate** | How many times per second InputBridge sends output data |
| **Dynamic Rate** | Only send data on change (more efficient for slow-moving inputs) |
| **Battery LED** | Use the gamepad's RGB LED to indicate battery level |
| **Theme** | Select a built-in or custom colour theme |
| **Close to tray** | The close button hides the window to the system tray |
| **Start minimized** | Start hidden in the tray |

The tray menu has Show/Hide, switches for the OSC and WebSocket servers, a status line and Quit. GNOME needs the AppIndicator extension.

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
