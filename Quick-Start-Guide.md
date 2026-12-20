# Quick Start Guide

This guide walks you through setting up InputBridge for the first time - from launching the application to streaming your controller's axes to another application over OSC or WebSocket.

**Time required:** about 10 minutes.

---

## Step 1 - Download and Launch

Download the latest build for your platform from the [Releases](../../releases) page:

| Platform | File |
|---|---|
| Windows | `InputBridge-Windows-<version>.zip` - extract and run `InputBridge.exe` |
| Windows on ARM | `InputBridge-Windows-arm64-<version>.zip` |
| Linux (AppImage) | `InputBridge-<version>.AppImage` - `chmod +x` then run |
| Linux (Flatpak) | `InputBridge-<version>.flatpak` - install with `flatpak install` |
| Linux (tarball) | `InputBridge-Ubuntu-<version>.tar.gz`, `InputBridge-Fedora-<version>.tar.gz` or `InputBridge-Arch-<version>.tar.gz` |
| macOS (Apple Silicon) | `InputBridge-macOS-<version>.zip` - extract and run `InputBridge` |

On Linux arm64 (Raspberry Pi, ARM laptops, handhelds) use the same names with `-arm64` added: `InputBridge-<version>-arm64.AppImage`, `InputBridge-<version>-arm64.flatpak`, and `InputBridge-Ubuntu-arm64-<version>.tar.gz` or `InputBridge-Fedora-arm64-<version>.tar.gz`. There is no Arch arm64 build.

No installer is needed. InputBridge is portable and stores all its data (profiles, protocols, preferences) in folders next to the executable.

> **Windows users:** If you want to hide your controller from other applications, install [HidHide](https://github.com/nefarius/HidHide) before launching InputBridge. This is optional - everything else works without it.

---

## Step 2 - Connect Your Controller

1. Plug in (or connect via Bluetooth) your gamepad, steering wheel, or flight stick **before or after** launching InputBridge.
2. Click **Devices** in the left sidebar.
3. Your device should appear in the list within a second. Each connected device shows its name, type, axes, and buttons.

If nothing appears, check that SDL3 can see the device (try a tool like `jstest` on Linux or `joy.cpl` on Windows to confirm the OS detects it).

> **Wii Remote or Balance Board:** these need to be paired over Bluetooth first and are handled a bit differently from other controllers. See [User Interface → Wii Remote & Balance Board](User-Interface#wii-remote--balance-board) for pairing steps and a Linux permissions note.

---

## Step 3 - Choose a Protocol

A **Protocol** defines which data fields get sent and what OSC paths or WebSocket keys they use. You need at least one **Output** protocol before data will flow.

### Option A - Use a Built-in Template (Fastest)

1. Click **Protocols** in the left sidebar.
2. Click **+ New Protocol**.
3. Give it a name (e.g. `My Racing Setup`), set **Transport** to `OSC`, and **Direction** to `Output`.
4. In the **Template** dropdown, choose one if available, or leave it as `None` and click **Create**.
5. In the editor panel on the right, tick the fields you want to send - for a steering wheel, that is typically **Steering / Yaw**, **Throttle**, and **Brake** under the **Analog Axes** category.
6. The protocol is saved automatically.

### Option B - Import a Template

1. Click **Protocols → Import…**
2. Navigate to the `protocols/templates/` folder next to the executable.
3. Select a template such as `MPV_OSC_Car.json` and click **Import**.

This creates a ready-made protocol with all common fields pre-configured for that use case. Templates ship for MPV (car, helicopter, airplane), BackAlleyRacing (WebSocket) and Resonite (gamepad).

---

## Step 4 - Map Your Controller Axes

Now tell InputBridge which physical axis corresponds to each protocol field.

1. Click **Input** in the left sidebar.
2. If no profile exists, open the **Profiles** page, type a name and click **Create New**.
3. Select your new profile from the dropdown.
4. In the **Protocol** dropdown at the top, select the output protocol you just created (e.g. `My Racing Setup`).
5. For each field you enabled (Steering, Throttle, Brake, etc.) click the **Bind** button next to it and move the physical axis on your controller. InputBridge will detect the largest axis movement and assign it automatically.
6. Repeat for any button mappings you want.

> The **Diagnostics** page shows what is being sent. Only fields with a device assignment or a constant are sent.

---

## Step 5 - Start the OSC Server

1. Click **Network** in the left sidebar.
2. Under **OSC Server**, confirm the **Send Host** (`127.0.0.1` for same-machine, or the IP of your target device), **Send Port** (`9066` default), and **Receive Port** (`9068` default).
3. Select your output protocol from the **Output Protocol** dropdown in the OSC section.
4. Click **Start OSC**.

The status indicator turns green and the log area shows `OSC server started. Sending to 127.0.0.1:9066, Listening on port 9068`.

> **Tip:** If you are sending to a different machine on your local network, change the Send Host to that machine's IP address.

---

## Step 6 - Verify Data is Flowing

Move your controller axes. In the Network log you will see `Recv:` lines as incoming OSC messages are echoed (if another application is sending back), or you can use a tool like [OSCDataMonitor](https://www.kasperkamperman.com/blog/processing-code/osc-datamonitor/) or [Protokol](https://hexler.net/protokol) on the receiving end to watch the outgoing messages arrive.

Alternatively, open the **Diagnostics** page to watch the outgoing messages in real time.

---

## Step 7 (Optional) - Start the WebSocket Server

If your target application uses WebSocket instead of OSC:

1. In **Network**, scroll to **WebSocket Server**.
2. Select your output protocol from the **Output Protocol** dropdown.
3. Set the **Port** (default `4269`) and click **Start**.
4. Connect your client to `ws://127.0.0.1:4269` (or the machine's IP).

---

## Step 8 (Optional) - Save as Your Default Profile

1. Go back to **Input**.
2. Your profile is already auto-saved whenever you make changes.
3. The last-used profile is restored automatically on the next launch.

---

## What Next?

| I want to… | Go to… |
|---|---|
| Send haptic feedback from my app back to the controller | [WebSocket Reference](WebSocket-Reference) or [OSC Reference](OSC-Reference) |
| Customise which OSC paths are used | [Protocol System](Protocol-System) |
| Prevent my controller from being seen by Steam or other apps | [Device Visibility](Device-Visibility) |
| Test without a physical controller | [User Interface → Virtual Devices](User-Interface#virtual-devices) |
| Change the theme or UI scale | [User Interface → Settings](User-Interface#settings) |
| Build InputBridge from source | [Building from Source](Building-from-Source) |
