- **include** (Optional): List of LCN port names to auto-expose. Supports wildcards (`*`). Default: `output1`, `output2`, `relay1`–`relay8`.
- **exclude** (Optional): List of ports to exclude from the `include` set. Supports wildcards.

Manually defined entities supplement or override the auto-exposed set. Each entity type holds a map of named entities (the key is a free-form identifier). All entity types accept a **name** field (Optional) for the friendly name shown in Home Assistant.

| Entity type | Field | Accepted values |
|-------------|-------|-----------------|
| `lights` | `target` | `output1`–`output4` |
| `switches` | `target` | `relay1`–`relay8` |
| `sensors` | `source` | `variable1`–`variable12`, `setpoint1`–`setpoint2`, `threshold*`, `led1`–`led12` |
| `binary_sensors` | `source` | `binsensor1`–`binsensor8` |
| `numbers` | `target` | `variable1`–`variable12`, `setpoint1`–`setpoint2`, `threshold*` |
| `selects` | `target` | `led1`–`led12` |
| `covers` | `target` | `motor1`–`motor4` |
| `climates` | `temperature` | `r1varsetpoint` or `r2varsetpoint` |
| `climates` | `current_temperature` | `variable1`–`variable12` |

**Full example:**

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
          temperature: "r1varsetpoint"
          current_temperature: "variable3"
```
