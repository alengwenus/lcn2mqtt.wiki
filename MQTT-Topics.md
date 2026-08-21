# MQTT Topics

All topics are relative to the module's base prefix:

```
<base_topic>/module/<seg_id>/<addr_id>/<subtopic>
```

or, for groups:

```
<base_topic>/group/<seg_id>/<addr_id>/<subtopic>
```

where `<base_topic>` is configured via `mqtt.base_topic` (default: `lcn2mqtt`), `<seg_id>` is the LCN segment number, and `<addr_id>` is the module or group address number.

**Example:** For `base_topic: lcn2mqtt`, module in segment 0 with address 7, the relay 1 state topic is:

```
lcn2mqtt/module/0/7/relay/1/state
```

---

Each handler section below is split into two subsections:

- **Published topics** — lcn2mqtt publishes these when the device state changes. All published topics are retained, so a newly connecting client receives the last known value immediately without waiting for a device update. When `retained_broker_states: true` is configured, lcn2mqtt also reads the broker-retained payload of these topics at startup to restore state before the first device update arrives.
- **Command topics** — lcn2mqtt subscribes to these to receive control commands from other clients.

`{n}` denotes a numeric index; the valid range is stated in the description.

---

## Output Ports

Output ports control dimmable voltage outputs (1–4).

#### Published topics

| Topic | Payload | Description |
|-------|---------|-------------|
| `output/{n}/state` | `on` / `off` | Current on/off state of output `{n}` (1–4) |
| `output/{n}/brightness` | Float, e.g. `75.00` | Current brightness in percent (0.0–100.0) |

#### Command topics

| Topic | Payload | Description |
|-------|---------|-------------|
| `output/{n}/set` | `on` / `off` / float | Switch output or set brightness directly. `on`/`off` toggles using last known brightness. A float sets an absolute brightness (0.0–100.0). |
| `output/{n}/set_brightness` | Float (0.0–100.0) | Store a brightness value to be used on the next `on` command. |
| `output/{n}/set_transition` | Integer (ms) | Store a dimming transition time in milliseconds for subsequent commands. |

---

## Relays

Relay ports control binary on/off switching outputs (1–8).

#### Published topics

> The retained payload of `relay/{n}/state` is also read at startup when `retained_broker_states: true`.

| Topic | Payload | Description |
|-------|---------|-------------|
| `relay/{n}/state` | `on` / `off` | Current state of relay `{n}` (1–8) |

#### Command topics

| Topic | Payload | Description |
|-------|---------|-------------|
| `relay/{n}/set` | `on` / `off` / `toggle` | Switch relay to on, off, or toggle its current state |
| `relay/{n}/get` | None | Request the current state of relay `{n}` from the device; result is published to `relay/{n}/state` |
| `relay/get` | None | Request the current state of all relays (1–8); results are published to `relay/{n}/state` |

---

## Binary Sensors

Binary sensor ports report the on/off state of 8 binary inputs.

#### Published topics

> The retained payload of `binsensor/{n}/state` is also read at startup when `retained_broker_states: true`.

| Topic | Payload | Description |
|-------|---------|-------------|
| `binsensor/{n}/state` | `on` / `off` | Current state of binary sensor `{n}` (1–8) |

#### Command topics

| Topic | Payload | Description |
|-------|---------|-------------|
| `binsensor/{n}/get` | None | Request the current state of binary sensor `{n}` from the device |
| `binsensor/get` | None | Request the current state of all binary sensors (1–8) |

---

## LED Status Outputs

LED status outputs reflect the state of the 12 programmable LED indicators on a module.

#### Published topics

> The retained payload of `led/{n}/state` is also read at startup when `retained_broker_states: true`.

| Topic | Payload | Description |
|-------|---------|-------------|
| `led/{n}/state` | `on` / `off` / `blink` / `flicker` | Current state of LED `{n}` (1–12) |

#### Command topics

| Topic | Payload | Description |
|-------|---------|-------------|
| `led/{n}/set` | `on` / `off` / `blink` / `flicker` | Set the state of LED `{n}` (case-insensitive) |
| `led/{n}/get` | None | Request the current state of LED `{n}` from the device |
| `led/get` | None | Request the current state of all LEDs (1–12) |

---

## Motors (via Relays)

Motors connected via relay pairs (1–4). Each motor uses two relay channels: one for opening and one for closing.

#### Published topics

| Topic | Payload | Description |
|-------|---------|-------------|
| `motor/{n}/state` | `open` / `closed` / `opening` / `closing` | Current movement state of motor `{n}` (1–4) |
| `motor/{n}/position` | Integer (0–100) | Current position in percent (0 = closed, 100 = open). Only published when `position_mode` is `module` or `bs4`. |

#### Command topics

| Topic | Payload | Description |
|-------|---------|-------------|
| `motor/{n}/set` | `open` / `up` / `close` / `down` / `stop` | Move motor `{n}` in the specified direction or stop it |
| `motor/{n}/set_position` | Integer (0–100) | Move motor to an absolute position. Only supported when `position_mode` is `module` or `bs4`. |

---

## Motor (via Outputs)

A single motor driven by the two voltage output ports (output 1 = up, output 2 = down). Configured as `motor_outputs` in the device configuration.

#### Published topics

| Topic | Payload | Description |
|-------|---------|-------------|
| `motor/outputs/state` | `open` / `closed` / `opening` / `closing` / `unknown` | Current movement state of the outputs motor |
| `motor/outputs/position` | Integer (0–100) | Current position in percent. Only published when `position_mode` is `module`. |

#### Command topics

| Topic | Payload | Description |
|-------|---------|-------------|
| `motor/outputs/set` | `open` / `up` / `close` / `down` / `stop` | Move the outputs motor in the specified direction or stop it |
| `motor/outputs/set_position` | Integer (0–100) | Move the outputs motor to an absolute position. Only supported when `position_mode` is `module`. |

---

## Variables

Analog variable ports (1–12) for measuring physical quantities such as temperature, voltage, or humidity.

The reported value and the set payload are both expressed in the unit configured for the variable (`native` by default). See [Configuration](Configuration#variable) for available units.

#### Published topics

> The retained payload of `variable/{n}/state` is also read at startup when `retained_broker_states: true`.

| Topic | Payload | Description |
|-------|---------|-------------|
| `variable/{n}/state` | Float | Current value of variable `{n}` (1–12) in the configured unit |

#### Command topics

| Topic | Payload | Description |
|-------|---------|-------------|
| `variable/{n}/set` | Float | Set variable `{n}` to an absolute value (in the configured unit) |
| `variable/{n}/shift` | Float | Shift the current value of variable `{n}` by a relative amount (in the configured unit) |
| `variable/{n}/get` | None | Request the current value of variable `{n}` from the device; result is published to `variable/{n}/state` |

---

## Setpoints

Regulator setpoints (1–2) used to control heating/cooling regulators. Each setpoint can be locked to prevent changes from the LCN bus.

#### Published topics

> The retained payloads of `setpoint/{n}/state` and `setpoint/{n}/locked` are also read at startup when `retained_broker_states: true`.

| Topic | Payload | Description |
|-------|---------|-------------|
| `setpoint/{n}/state` | Float with unit | Current setpoint value of setpoint `{n}` (1–2) in the configured unit |
| `setpoint/{n}/locked` | `on` / `off` | Whether setpoint `{n}` is currently locked |

#### Command topics

| Topic | Payload | Description |
|-------|---------|-------------|
| `setpoint/{n}/set` | Float | Set setpoint `{n}` to an absolute value (in the configured unit) |
| `setpoint/{n}/shift` | Float | Shift the current value of setpoint `{n}` (relative to the current value) |
| `setpoint/{n}/offset` | Float | Shift setpoint `{n}` relative to its programmed value |
| `setpoint/{n}/lock` | `on` / `off` / Float | Lock or unlock the regulator. When a float value is given, the regulator is locked at that value. |
| `setpoint/{n}/get` | None | Request the current value of setpoint `{n}` from the device; results are published to `setpoint/{n}/state` and `setpoint/{n}/locked` |

---

## Thresholds

Threshold registers are used for trigger comparisons. LCN modules support up to 4 threshold registers with up to 5 thresholds each. `{r}` is the register number (1–4) and `{n}` is the threshold index within the register (1–5).

#### Published topics

> The retained payloads of `threshold/{r}/{n}/state` and `threshold/{r}/{n}/locked` are also read at startup when `retained_broker_states: true`.

| Topic | Payload | Description |
|-------|---------|-------------|
| `threshold/{r}/{n}/state` | Float | Current value of threshold `{n}` in register `{r}` |
| `threshold/{r}/{n}/locked` | `on` / `off` | Whether threshold `{r}/{n}` is currently locked |

#### Command topics

| Topic | Payload | Description |
|-------|---------|-------------|
| `threshold/{r}/{n}/shift` | Float | Shift the current threshold value by a relative amount |
| `threshold/{r}/{n}/offset` | Float | Shift the threshold relative to its programmed value |
| `threshold/{r}/{n}/lock` | `on` / `off` | Lock or unlock the threshold |
| `threshold/{r}/get` | None | Request the current values of all thresholds in register `{r}` from the device; results are published to `threshold/{r}/{n}/state` |

---

## Logic Operations

Logic operations (1–4) combine the led states of a module using logic operators. Each logic operation reports whether `none`, `some`, or `all` of its chained inputs evaluate to true.

#### Published topics

> The retained payload of `logic_op/{n}/state` is also read at startup when `retained_broker_states: true`.

| Topic | Payload | Description |
|-------|---------|-------------|
| `logic_op/{n}/state` | `none` / `some` / `all` | Current state of logic operation `{n}` (1–4) |

#### Command topics

| Topic | Payload | Description |
|-------|---------|-------------|
| `logic_op/{n}/get` | None | Request the current state of logic operation `{n}` from the device; result is published to `logic_op/{n}/state` |
| `logic_op/get` | None | Request the current state of all logic operations (1–4); results are published to `logic_op/{n}/state` |

---

## Extra / Raw Commands

These topics provide low-level access to LCN features.

#### Command topics

| Topic | Payload | Description |
|-------|---------|-------------|
| `pck/set` | PCK string | Send a raw PCK command string directly to the LCN module |
| `dyn_text/{n}/set` | Text string | Set the dynamic text for display row `{n}` (1–4) on the module's display |

---
