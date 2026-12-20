# WebSocket Reference

InputBridge's WebSocket server accepts standard WebSocket connections on port `4269` (configurable). It supports both outgoing data (controller fields broadcast to all connected clients) and incoming haptic commands (JSON messages sent from a client).

**Default URL:** `ws://127.0.0.1:4269`

The complete haptic command list, with argument names, is in [Haptic Reference](https://github.com/marsmaantje/InputBridge/blob/main/docs/Haptic_Reference.md).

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
| `device` | Virtual device id of a haptic target set up on the **Output** page (not an SDL id). One id can point at several devices. |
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
| `"slope_feedback"` | `position` as start_position (0–8), `end_position` (0–9), `strength` as start_strength (1–8), `amplitude` as end_strength (1–8) | Resistance ramping linearly between two positions |
| `"multi_position_feedback"` | `strengths`: array of 10 ints (0–8), one per trigger position | Independent resistance strength at every position |
| `"multi_position_vibration"` | `frequency` (0–255), `amplitudes`: array of 10 ints (0–8), one per trigger position | Independent vibration amplitude at every position, shared frequency |
| `"bow"` | `start_position`, `end_position`, `strength`, `snap_force` | Bow/tension effect |
| `"galloping"` | `start_position`, `end_position`, `first_foot`, `second_foot`, `frequency` | Galloping rhythm |
| `"machine"` | `start_position`, `end_position`, `amplitude_a`, `amplitude_b`, `frequency`, `period` | Machine/motor vibration |

`multi_position_feedback` and `multi_position_vibration` take a JSON array rather than named scalar fields, since each covers all 10 trigger positions at once:

```json
{
  "device": 1,
  "type": "gamepad",
  "effect": "dualsense_trigger",
  "params": {
    "trigger":      "right",
    "effect_type":  "multi_position_vibration",
    "frequency":    50,
    "amplitudes":   [0, 0, 0, 0, 5, 0, 0, 0, 0, 0]
  }
}
```

`slope_feedback` reuses the same `position`/`strength`/`end_position`/`amplitude` fields as the other scalar effects, just interpreted as start/end pairs:

```json
{
  "device": 1,
  "type": "gamepad",
  "effect": "dualsense_trigger",
  "params": {
    "trigger":       "left",
    "effect_type":   "slope_feedback",
    "position":      0,
    "end_position":  8,
    "strength":      1,
    "amplitude":     8
  }
}
```

---

### Xbox Impulse Trigger

Controls the Xbox controller's per-trigger impulse (vibration) motors.

```json
{
  "device": 1,
  "type": "gamepad",
  "effect": "xbox_trigger",
  "params": {
    "left_intensity":  80,
    "right_intensity": 40,
    "duration_ms":     150
  }
}
```

| Parameter | Type | Range | Description |
|---|---|---|---|
| `left_intensity` | int | 0–255 | Left trigger motor intensity |
| `right_intensity` | int | 0–255 | Right trigger motor intensity |
| `duration_ms` | int | > 0 | Duration in milliseconds |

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
| `duration_ms` | int | > 0 or −1 | Duration, use `-1` for infinite |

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
| `wave_type` | int | 0–4 | `0`=Sine, `1`=Square, `2`=Triangle, `3`=Sawtooth Up, `4`=Sawtooth Down. Other values play as Sine |
| `strength` | float | 0.0–1.0 | Overall output gain |
| `period` | int | ms | Duration of one full cycle |
| `magnitude` | float | 0.0–1.0 | Peak amplitude of the wave |
| `offset` | float | −1.0–1.0 | Mean value (centre point) |
| `phase` | int | 0–36000 | Starting phase in hundredths of a degree |
| `duration_ms` | int | > 0 or −1 | Duration, use `-1` for infinite |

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
| `duration_ms` | int | > 0 or −1 | Duration, use `-1` for infinite |

**Condition types:**

| Value | Name | Description |
|---|---|---|
| `0` | Spring | Restoring force toward centre - simulates steering self-centring |
| `1` | Damper | Resistance proportional to velocity - slows movement |
| `2` | Inertia | Resistance proportional to acceleration - simulates weight |
| `3` | Friction | Constant resistance regardless of speed - simulates mechanical drag |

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

## Legacy Float Format

For backward compatibility, InputBridge also accepts a plain float value as a text frame (comma or period as decimal separator):

```
0.75
```

This is interpreted as a constant force value on device 0, converted to a strength in the range the OutputMapper expects. This format is deprecated, use the JSON structure above for all new integrations.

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
