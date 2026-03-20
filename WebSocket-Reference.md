# WebSocket Reference

InputBridge's WebSocket server accepts standard WebSocket connections on port `4269` (configurable). It supports both outgoing data (controller fields broadcast to all connected clients) and incoming haptic commands (JSON messages sent from a client).

**Default URL:** `ws://127.0.0.1:4269`

---

## Outgoing Data (InputBridge → Client)

When an Output Protocol is selected and the WebSocket server is running, InputBridge broadcasts each enabled field's current value to all connected clients. The message format depends on the active protocol version and the field type.

Outgoing messages are plain text or JSON depending on the protocol. For custom protocols defined in the Protocol Editor, each field is sent on its configured WebSocket key.

---

## Incoming Haptic Commands (Client → InputBridge)

Clients send JSON text frames to trigger haptic effects. All messages share a common top-level structure:

```json
{
  "device": <integer>,
  "type":   "<string>",
  "effect": "<string>",
  "params": { ... }
}
```

| Field | Description |
|---|---|
| `device` | SDL Joystick Instance ID of the target device. Use `1` for the first connected device. |
| `type` | Device category: `"gamepad"`, `"steering_wheel"`, or `"flight_stick"` |
| `effect` | Effect name (see below) |
| `params` | Effect-specific parameters object |

---

## Gamepad Effects

### Rumble

Triggers low- and high-frequency motor vibration.

```json
{
  "device": 1,
  "type": "gamepad",
  "effect": "rumble",
  "params": {
    "large_magnitude": 0.8,
    "small_magnitude": 0.2,
    "duration_ms": 500
  }
}
```

| Parameter | Type | Range | Description |
|---|---|---|---|
| `large_magnitude` | float | 0.0–1.0 | Low-frequency (large) motor strength |
| `small_magnitude` | float | 0.0–1.0 | High-frequency (small) motor strength |
| `duration_ms` | int | > 0 | Duration in milliseconds |

### DualSense Adaptive Triggers

Controls the Sony DualSense PS5 adaptive trigger mechanisms.

```json
{
  "device": 1,
  "type": "gamepad",
  "effect": "dualsense_trigger",
  "params": {
    "trigger":      "right",
    "effect_type":  "feedback",
    "position":     4,
    "strength":     6
  }
}
```

| Parameter | Values | Description |
|---|---|---|
| `trigger` | `"left"`, `"right"`, `"both"` | Which trigger to affect |
| `effect_type` | See table below | Type of trigger effect |

**Effect Types:**

| `effect_type` | Parameters | Description |
|---|---|---|
| `"off"` | *(none)* | Disable adaptive trigger effect |
| `"feedback"` | `position` (0–9), `strength` (0–8) | Resistance from a position along the trigger |
| `"weapon"` | `start_position` (2–7), `end_position` (start+1–8), `strength` (0–8) | Click/snap at a specific point |
| `"vibration"` | `position` (0–9), `amplitude` (0–8), `frequency` (0–255) | Vibration at a position |
| `"bow"` | `start_position`, `end_position`, `strength`, `snap_force` | Bow/tension effect |
| `"galloping"` | `start_position`, `end_position`, `first_foot`, `second_foot`, `frequency` | Galloping rhythm |
| `"machine"` | `start_position`, `end_position`, `amplitude_a`, `amplitude_b`, `frequency`, `period` | Machine/motor vibration |

---

## Steering Wheel and Flight Stick Effects

### Constant Force

A steady directional force. On flight sticks, the force is applied on both pitch and roll axes.

```json
{
  "device": 1,
  "type": "steering_wheel",
  "effect": "constant",
  "params": {
    "strength": 0.5,
    "duration_ms": 1000
  }
}
```

| Parameter | Type | Range | Description |
|---|---|---|---|
| `strength` | float | −1.0–1.0 | Force magnitude and direction |
| `duration_ms` | int | > 0 or −1 | Duration; use `-1` for infinite |

### Periodic Effect

A repeating waveform effect for engine vibration, road texture, and similar sensations.

```json
{
  "device": 1,
  "type": "steering_wheel",
  "effect": "periodic",
  "params": {
    "wave_type":  1,
    "strength":   1.0,
    "period":     100,
    "magnitude":  0.5,
    "offset":     0.0,
    "phase":      0,
    "duration_ms": 2000
  }
}
```

| Parameter | Type | Range | Description |
|---|---|---|---|
| `wave_type` | int | 0–3 | `0`=Sine, `1`=Triangle, `2`=Sawtooth Up, `3`=Sawtooth Down |
| `strength` | float | 0.0–1.0 | Overall output gain |
| `period` | int | ms | Duration of one full cycle |
| `magnitude` | float | 0.0–1.0 | Peak amplitude of the wave |
| `offset` | float | −1.0–1.0 | Mean value (centre point) |
| `phase` | int | 0–36000 | Starting phase in hundredths of a degree |
| `duration_ms` | int | > 0 or −1 | Duration; use `-1` for infinite |

### Condition Effect

A position-dependent force. On flight sticks, applies simultaneously to pitch and roll.

```json
{
  "device": 1,
  "type": "steering_wheel",
  "effect": "condition",
  "params": {
    "slot":           0,
    "condition_type": 0,
    "right_sat":      1.0,
    "left_sat":       1.0,
    "right_coeff":    0.5,
    "left_coeff":     0.5,
    "deadband":       0.1,
    "center":         0.0,
    "duration_ms":    -1
  }
}
```

| Parameter | Type | Range | Description |
|---|---|---|---|
| `slot` | int | 0–max | Effect slot. Multiple slots allow independent effects to run simultaneously. Default `0`. |
| `condition_type` | int | 0–3 | `0`=Spring, `1`=Damper, `2`=Inertia, `3`=Friction |
| `right_sat` | float | 0.0–1.0 | Saturation on the positive side |
| `left_sat` | float | 0.0–1.0 | Saturation on the negative side |
| `right_coeff` | float | −1.0–1.0 | Slope on the positive side |
| `left_coeff` | float | −1.0–1.0 | Slope on the negative side |
| `deadband` | float | 0.0–1.0 | Range around centre with no force |
| `center` | float | −1.0–1.0 | Centre point of the effect |
| `duration_ms` | int | > 0 or −1 | Duration; use `-1` for infinite |

**Condition types:**

| Value | Name | Description |
|---|---|---|
| `0` | Spring | Restoring force toward centre — simulates steering self-centring |
| `1` | Damper | Resistance proportional to velocity — slows movement |
| `2` | Inertia | Resistance proportional to acceleration — simulates weight |
| `3` | Friction | Constant resistance regardless of speed — simulates mechanical drag |

### Gain

Sets the global haptic output gain for a device (0–100%).

```json
{
  "device": 1,
  "type": "steering_wheel",
  "effect": "gain",
  "params": {
    "value": 80
  }
}
```

---

## RPM LED Bar

Sets the RPM LED strip on connected steering wheels that support it (Fanatec, Logitech, Thrustmaster).

```json
{
  "type":   "wheel",
  "effect": "led_rpm",
  "params": {
    "value": 0.75
  }
}
```

`value` is a normalised 0.0–1.0 float representing the fraction of the LED bar to illuminate.

> This message uses the MarsmaantjeNew protocol variant. Ensure your WebSocket server has that protocol selected.

---

## Legacy Float Format

For backward compatibility, InputBridge also accepts a plain float value as a text frame (comma or period as decimal separator):

```
0.75
```

This is interpreted as a constant force value on device 0, converted to a strength in the range the OutputMapper expects. This format is deprecated; use the JSON structure above for all new integrations.

---

## Connecting from JavaScript

```javascript
const ws = new WebSocket('ws://127.0.0.1:4269');

ws.onopen = () => {
  // Trigger a rumble
  ws.send(JSON.stringify({
    device: 1,
    type: 'gamepad',
    effect: 'rumble',
    params: { large_magnitude: 0.6, small_magnitude: 0.3, duration_ms: 300 }
  }));
};

ws.onmessage = (event) => {
  // Receive output data from InputBridge
  console.log(event.data);
};
```

---

## Error Handling

If an incoming message cannot be parsed as JSON, or does not match any known haptic command format, InputBridge will log it in the WebSocket log panel with a **red tint** to indicate the message was unrecognised. No haptic effect will be triggered for that message.

Common causes:
- Malformed JSON (missing quotes, trailing commas)
- Unknown `type` / `effect` combination
- Missing required parameters in `params`
- Sending to a WebSocket server that has no Input Protocol selected
