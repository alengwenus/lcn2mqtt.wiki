# Home Assistant Integration

lcn2mqtt supports [Home Assistant MQTT Discovery](https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery), which allows LCN devices to appear in Home Assistant automatically — no manual HA configuration needed.

This page documents the `homeassistant:` subsection within each module entry under [`devices:`](Configuration#devices-parameters) in `configuration.yaml`. It controls which LCN ports are exposed as Home Assistant entities and how those entities are named and configured.

---

## `include` and `exclude`

The `include` and `exclude` fields control which LCN ports are **automatically** turned into Home Assistant entities.

**Configuration variables:**
- **include** (Optional): List of LCN port names to auto-expose. Supports wildcards (`*`, `?`). Defaults to `output1`, `output2`, `relay1`–`relay8`.
- **exclude** (Optional): List of ports to remove from the `include` set. Supports wildcards.

```yaml
devices:
  m000007:
    homeassistant:
      include: ["output*", "relay*", "variable1"]
      exclude: ["relay5", "relay6", "relay7", "relay8"]
```

The automatic mapping from LCN port to Home Assistant entity type is:

| LCN port pattern | HA platform |
|-----------------|-------------|
| `output1`–`output4` | `light` |
| `relay1`–`relay8` | `switch` |
| `binsensor1`–`binsensor8` | `binary_sensor` |
| `variable1`–`variable12`, `setpoint1`–`setpoint2`, `threshold*` | `number` |
| `led1`–`led12` | `select` |
| `motor1`–`motor4`, `motor_outputs` | `cover` |

---

## Manually defined entities

Manually defined entities supplement or override the auto-exposed set. Each platform type holds a map of named entities — the key is a free-form identifier unique within the module. All entity types accept a **name** field for the friendly name shown in Home Assistant.

| Entity type | Field | Accepted values |
|-------------|-------|-----------------|
| `lights` | `target` | `output1`–`output4` |
| `switches` | `target` | `relay1`–`relay8` |
| `sensors` | `source` | `variable1`–`variable12`, `setpoint1`–`setpoint2`, `threshold*`, `led1`–`led12` |
| `binary_sensors` | `source` | `binsensor1`–`binsensor8` |
| `numbers` | `target` | `variable1`–`variable12`, `setpoint1`–`setpoint2`, `threshold*` |
| `selects` | `target` | `led1`–`led12` |
| `covers` | `target` | `motor1`–`motor4`, `motor_outputs` |
| `climates` | `temperature`<br>`current_temperatur` | `setpoint1`, `setpoint2`<br>`variable1`–`variable12` |


---

## Full example

```yaml
devices:
  m000007:
    output1:
      transition: 2000
    variable3:
      unit: "celsius"
    setpoint1:
      unit: "celsius"
    homeassistant:
      include: ["output*", "relay*", "variable1"]
      exclude: ["relay5", "relay6", "relay7", "relay8"]
      lights:
        living_room:
          name: "Living Room Light"
          target: "output1"
      switches:
        kitchen_socket:
          name: "Kitchen Socket"
          target: "relay3"
      sensors:
        temperature:
          name: "Temperature"
          source: "variable3"
      binary_sensors:
        window_contact:
          name: "Window Contact"
          source: "binsensor1"
      numbers:
        heating_setpoint:
          name: "Heating Setpoint"
          target: "setpoint1"
      selects:
        status_led:
          name: "Status LED"
          target: "led1"
      covers:
        living_room_blind:
          name: "Living Room Blind"
          target: "motor1"
      climates:
        thermostat:
          name: "Thermostat"
          temperature: "setpoint1"
          current_temperature: "variable3"
```

## Entity configuration variables

The discovery information of each defined entity can be supplemented by the configuration variables of the respective platform (e.g., for covers: https://www.home-assistant.io/integrations/cover.mqtt/#cover-mqtt-configuration-variables).

**Example:**
To change the device class of the window contact sensor from the example above, the `device_category` variable can be added:

```yaml
      binary_sensors:
        window_contact:
          name: "Window Contact"
          source: "binsensor1"
          device_category: window
```
