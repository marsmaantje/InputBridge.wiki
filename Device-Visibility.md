# Device Visibility

Each device in the Devices section has a **"Hide from other applications"** toggle. When enabled, InputBridge acquires exclusive control of that device so no other process on the system receives input from it, while InputBridge itself continues to read it normally.

This is useful when you want a physical steering wheel or flight stick to be **exclusively** used by InputBridge — for example, to prevent a VR application or a game from also reading the controller and conflicting with InputBridge's output.

---

## Platform Implementations

The hiding mechanism differs per platform and uses the best available system API:

| Platform | Mechanism | Notes |
|---|---|---|
| **Windows** | [HidHide](https://github.com/nefarius/HidHide) kernel-mode filter driver | Must be installed separately before use |
| **Linux** | `EVIOCGRAB` exclusive evdev grab | Grabs both `eventN` and `jsN` device nodes; no extra packages required |
| **macOS** | `IOHIDOptionsTypeSeizeDevice` (IOKit) | Available on all modern macOS versions |

If the required mechanism is unavailable (for example, HidHide is not installed on Windows), the **"Hide from other applications"** checkbox is shown greyed out with an explanatory message.

---

## Windows — HidHide

HidHide is a third-party kernel-mode driver by [Nefarius Software Solutions](https://github.com/nefarius/HidHide). It works by intercepting device access at the driver level.

### Installation

1. Download the latest HidHide installer from the [HidHide releases page](https://github.com/nefarius/HidHide/releases).
2. Run the installer and reboot when prompted.
3. Launch InputBridge — the **"Hide from other applications"** checkbox will now be available.

InputBridge adds itself to the HidHide allow-list automatically on startup, so it always retains access to any device it hides.

### Steam Input Compatibility

When HidHide is active, an additional **"Keep Steam Input access"** checkbox appears (enabled by default). When checked, `steam.exe` is also added to the HidHide allow-list, ensuring Steam Input features (gyro, haptics, controller glyphs, and Steam overlay) continue to work even when the device is hidden from other applications.

Uncheck this box only if you specifically want to prevent Steam from seeing the device.

### Persistence Across Restarts

HidHide's block-list is stored in the kernel driver and **persists across application restarts and reboots**. If InputBridge exits normally, it removes the device from the block-list on shutdown.

If InputBridge exits unexpectedly (crash, force-quit) while a device is hidden, the device remains hidden until InputBridge is launched again (which will clean up automatically) or until you manually clear the block-list using the [HidHide Configuration Client](https://github.com/nefarius/HidHide).

---

## Linux — evdev Grab

On Linux, InputBridge uses `EVIOCGRAB` to take an exclusive grab on the device's evdev event node. It also opens the corresponding `/dev/input/jsN` node to prevent any access through the legacy joystick interface.

### Permissions

Your user account must have read/write access to `/dev/input/event*` nodes. The recommended approach is to add your user to the `input` group:

```bash
sudo usermod -a -G input $USER
```

Log out and back in for the group change to take effect.

Alternatively, udev rules can grant per-device permissions.

### Behaviour

The grab is held for as long as InputBridge is running with the device hidden. When the **"Hide from other applications"** toggle is unchecked or InputBridge exits (normally or abnormally), the kernel automatically releases the grab — there is no persistent state to clean up on Linux.

---

## macOS — IOKit Seize

On macOS, InputBridge calls `IOHIDDeviceSetValue` with `kIOHIDOptionsTypeSeizeDevice` to seize the HID device. The seize is held while the toggle is active.

Like Linux, macOS releases the seize automatically when InputBridge exits, regardless of whether the exit was clean.

No additional software installation is required.

---

## Tips and Caveats

**Multiple devices:** Each device is hidden independently. You can hide a steering wheel while leaving a gamepad visible to other applications.

**VirtualDevices are never hidden:** Virtual devices created in InputBridge are SDL virtual joysticks. They cannot be hidden because they are not backed by real hardware — they are already invisible to most applications.

**Controller combos:** If you use a button box or pedal unit that registers as a separate HID device from the wheel, you must hide each device individually.

**Testing the hide:** After enabling the hide, open the game or application you want to exclude and confirm it no longer sees the controller. On Windows, `joy.cpl` (the Windows joystick control panel) will show the device as having no axes or buttons when HidHide is blocking it.
