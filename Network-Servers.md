# Network Servers

InputBridge includes two independent network servers: an **OSC server** (UDP) and a **WebSocket server** (TCP). Both can run simultaneously. Each server handles both **outgoing** data (controller axes and buttons sent to a remote application) and **incoming** commands (haptic effects received from a remote application).

---

## OSC Server

OSC (Open Sound Control) uses UDP packets. It is the lowest-latency option and is natively supported by VRChat, Resonite, ChilloutVR, TouchDesigner, Max/MSP, Pure Data, and many other applications.

### Configuration

| Setting | Default | Description |
|---|---|---|
| **Send Host** | `127.0.0.1` | IP address InputBridge sends outgoing data to. Use the remote machine's IP for network play. |
| **Send Port** | `9066` | UDP port for outgoing messages. The remote application must listen on this port. |
| **Receive Port** | `9068` | UDP port InputBridge listens on for incoming haptic commands. |
| **Output Protocol** | *(none)* | The protocol definition that determines which fields are sent and their OSC paths. |
| **Input Protocol** | *(none)* | The protocol definition used to match incoming OSC paths to haptic handlers. If empty, the built-in default paths (`/haptic/*`) are always active. With a protocol selected, a field it lists uses its own path and enabled flag. |
| **Output Enabled** | On | When off, no outgoing OSC data is sent (server still runs and can receive). |
| **Input Enabled** | On | When off, incoming OSC messages are logged but not dispatched to haptic handlers. |

### Starting and Stopping

Click **Start OSC** to start the server. The button changes to **Stop OSC** while running. The status indicator next to the button shows **Running** (green) or **Stopped** (red).

A second indicator shows **Connected** (green) or **Send Error** (red) depending on whether the last outgoing packet was delivered without error.

### Known Clients

The **Known Clients** section lists every source IP:port that has sent at least one incoming OSC message this session. This is useful for confirming that your remote application is reaching InputBridge.

### Log

The OSC log shows timestamped entries for:

- Server start and stop events
- Every received message (path and argument values)
- Client inactivity timeouts (after no message for the configured timeout period, haptic effects are stopped)

**Invalid paths** (OSC paths that don't match any known handler or the current input protocol) are displayed in **red** so they stand out immediately.

---

## WebSocket Server

The WebSocket server accepts standard WebSocket connections. Clients send JSON haptic command messages, InputBridge broadcasts output data as JSON. This transport is well-suited for browser-based applications and game engines with built-in WebSocket support.

### Configuration

| Setting | Default | Description |
|---|---|---|
| **Port** | `4269` | TCP port the server listens on. |
| **Output Protocol** | *(none)* | Protocol definition for outgoing field data. |
| **Input Protocol** | *(none)* | Protocol definition for incoming JSON haptic messages. |
| **Output Enabled** | On | Toggle outgoing data. |
| **Input Enabled** | On | Toggle dispatching incoming commands. |

### Starting and Stopping

Click **Start** to start the server. The status line turns **Running** (green) or shows the error if the port is in use.

### Connected Clients

The **Connected Clients** section lists all currently-connected WebSocket clients by their IP:port.

### Log

The WebSocket log behaves identically to the OSC log. **Unrecognised messages** (JSON that doesn't parse or doesn't match a known haptic command format) are shown in **red**.

---

## Update Rate

The **Update Rate** panel (visible at the top of the Network section) controls how often outgoing data is sent:

| Setting | Description |
|---|---|
| **Rate (Hz)** | Number of times per second to send output data. Default is 60 Hz. |
| **Dynamic Rate** | When enabled, data is only sent when values have changed since the last frame, or at least once every 500 ms. This significantly reduces bandwidth for inputs that are held steady. |
| **Messages/sec** | Live readout of the actual outgoing rate measured over the last second. |

The update rate applies to both OSC and WebSocket outputs simultaneously.

---

## Sending to a Remote Machine

By default both servers use `127.0.0.1` (localhost). To send to another device on your local network:

1. Find the IP address of the target machine (e.g. `192.168.1.50`).
2. In the OSC Server panel, change **Send Host** to that IP.
3. Ensure the target machine's firewall allows the relevant UDP port (default `9066`).
4. For WebSocket, the server already listens on all interfaces (`0.0.0.0`), so a remote client can connect using InputBridge's machine's IP.

---

## Tray Switches

With a tray option enabled in Settings, the tray menu can start and stop the OSC and WebSocket servers separately, also while the window is hidden.

The tray menu closes after each click, also on these switches, so reopen it to change the second server. The switches show their state as ☑ and ☐.

---

## Server Settings Per Profile

The OSC and WebSocket server settings (host, ports, enable flags, and protocol selections) are stored **per mapping profile**. Switching profiles in the Input section applies those settings to the servers immediately. This lets different profiles point at different applications or use completely different ports.

---

## Inactivity Timeout

If InputBridge is receiving haptic commands from a remote application and that application stops sending for an extended period, the **inactivity timeout** fires:

- All active haptic effects on all devices are stopped.
- A `Clients timed out (no data). Stopping haptics.` line is written to the log.

This prevents motors from being left running indefinitely if the remote application crashes or disconnects.
