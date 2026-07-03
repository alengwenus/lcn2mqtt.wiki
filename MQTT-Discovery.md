# MQTT Discovery

lcn2mqtt supports [Home Assistant MQTT Discovery](https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery), which allows LCN devices to appear in Home Assistant automatically — no manual HA YAML configuration needed.

---

## Enabling discovery

Set `homeassistant.enabled: true` in `configuration.yaml`:

```yaml
homeassistant:
  enabled: true
  prefix: "homeassistant"   # must match HA's MQTT discovery prefix setting
  scan_modules: true        # scan the LCN bus for modules on startup
```

Or via environment variable:

```dotenv
LCN2MQTT__HOMEASSISTANT__ENABLED=true
```

When `scan_modules` is `true` (the default), lcn2mqtt queries the LCN bus on startup and publishes a discovery payload for every module it finds. When `false`, only modules explicitly listed under `devices:` in `configuration.yaml` get a discovery payload.

---

## Default exposed entities

When `homeassistant.include` is **not** set for a device, lcn2mqtt auto-exposes the following LCN ports by default:

| LCN port | HA entity type |
|----------|----------------|
| `output1` | `light` |
| `output2` | `light` |
| `relay1` … `relay8` | `switch` |

To change what is auto-exposed, use `include` / `exclude` in the device's `homeassistant` section (see below).

---

## Per-device entity configuration

Each device under `devices:` can have a `homeassistant:` section that controls which entities are published and how they appear in Home Assistant.

### `include` and `exclude`

`include` selects which LCN ports are **automatically** turned into HA entities.
`exclude` removes entries from the `include` set.
Both accept exact port names and glob wildcards (`*`, `?`).

```yaml
devices:
  m000007:
    homeassistant:
      include: ["output*", "relay*", "variable1", "led1"]
      exclude: ["relay5", "relay6", "relay7", "relay8"]
```

The automatic mapping from LCN port to HA entity type is:

| LCN port pattern | HA platform |
|-----------------|-------------|
| `output1` … `output4` | `light` |
| `relay1` … `relay8` | `switch` |
| `binsensor1` … `binsensor8` | `binary_sensor` |
| `variable1` … `variable12`, `setpoint1`, `setpoint2`, `threshold*` | `number` |
| `led1` … `led12` | `select` |
| `motor1` … `motor4` | `cover` |

### Manually defined entities

Entities can also be defined explicitly. Manual definitions let you set a custom `name` and pick exactly which LCN port to use. They are added on top of the `include`/`exclude` auto-set.

```yaml
devices:
  m000007:
    homeassistant:
      include: []   # disable auto-exposure; use only manual definitions

      lights:
        living_room:              # unique identifier within the module
          name: "Living Room Light"
          target: "output1"       # output1–output4

      switches:
        kitchen_socket:
          name: "Kitchen Socket"
          target: "relay3"        # relay1–relay8

      binary_sensors:
        window_contact:
          name: "Window Contact"
          source: "binsensor1"    # binsensor1–binsensor8

      sensors:
        temperature:
          name: "Temperature"
          source: "variable3"     # variable1–12, setpoint1–2, threshold*, led1–12

      numbers:
        heating_setpoint:
          name: "Heating Setpoint"
          target: "setpoint1"     # variable1–12, setpoint1–2, threshold*

      selects:
        status_led:
          name: "Status LED"
          target: "led1"          # led1–led12 — options: on, off, blink, flicker

      covers:
        living_room_blind:
          name: "Living Room Blind"
          target: "motor1"        # motor1–motor4

      climates:
        thermostat:
          name: "Thermostat"
          temperature: "r1varsetpoint"      # setpoint: r1varsetpoint or r2varsetpoint
          current_temperature: "variable3"  # variable: variable1–variable12
```

### Supported entity types at a glance

| HA platform | Key in config | LCN ports | Notes |
|-------------|--------------|-----------|-------|
| `light` | `lights` | `output1`–`output4` | Dimmable, brightness 0–100 % |
| `switch` | `switches` | `relay1`–`relay8`, `output1`–`output4` | On/off |
| `binary_sensor` | `binary_sensors` | `binsensor1`–`binsensor8` | Read-only, on/off |
| `sensor` | `sensors` | `variable1`–`variable12`, `setpoint1`–`setpoint2`, `threshold*`, `led1`–`led12` | Read-only |
| `number` | `numbers` | `variable1`–`variable12`, `setpoint1`–`setpoint2`, `threshold*` | Read/write |
| `select` | `selects` | `led1`–`led12` | Options: `on`, `off`, `blink`, `flicker` |
| `cover` | `covers` | `motor1`–`motor4`, `motor_outputs` | Open/close/stop |
| `climate` | `climates` | setpoint + variable | `temperature` must be a setpoint; `current_temperature` must be a variable |

---

## Bridge device in Home Assistant

In addition to module devices, lcn2mqtt publishes a **bridge device** with a `status` sensor that shows `online` or `offline`. This sensor reflects the bridge's MQTT Last Will and Testament and can be used in HA automations to detect when the bridge goes down.
