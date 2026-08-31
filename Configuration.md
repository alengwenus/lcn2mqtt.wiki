# Configuration

lcn2mqtt can be configured in three different ways:

1. **Environment variables** (e.g. `LCN2MQTT__LCN__HOST=...`)
2. **`.env` file** in the working directory
3. **YAML file** (`configuration.yaml`)

Settings are loaded in the given priority order. If a certain parameter is set multiple times, the definition with the highest priority overrides.

This means you can keep structural settings in `configuration.yaml` and override credentials via environment variables or the `.env` file without touching the YAML.

---

## Configuration syntax

For simplicity, the documentation will only refer to the YAML configuration method.

For the configuration using environment variables, each configuration parameter can be translated using the following syntax:

- environment variables always start with `LCN2MQTT__`
- keys are converted to uppercase
- each nesting is converted to a `__` (double underscore)
- the parameters are passed as they are (case sesnitive)

#### Example:

The following yaml configuration configures the unit of variable 3 and the ramp (transition) of output 1 of module 7 in segment 0.

```yaml


device:
  m000007:
    variable3:
      unit: "celsius"

    output1:
      transition: 0
```

When definig these parameters using environment variables, it translates to two variables:
```
LCN2MQTT__M000007__VARIABLE3__UNIT=celsius
LCN2MQTT__M000007__OUTPUT1__TRANSITION=0
```
---

## Parameter configuration

### Basic parameters

```yaml
# Example configuration entry:
log_level: "INFO"
retained_broker_states: true
```

**Configuration variables:**
- **log_level** (Optional): The applications's log level [`DEBUG`, `INFO`, `WARING`, `ERROR`]. Default is `"INFO"`
- **retained_broker_states** (Optional):


### LCN parameters

```yaml
# Example configuration entry:
lcn:
  host: 192.168.1.20
  port: 4114
  username: lcn_username
  password: lcn_password
  dim_mode: "STEP200"
  sk_num_tries: 0
  acknowledge_commands: false
```

**Configuration variables:**
- **host** (Required): The address (IP or DNS hostname) of the LCN-PCHK gateway.
- **port** (Optional): The port of the LCN-PCHK gateway. Default is `4114`.
- **username** (Required): Username to connect to the LCN-PCHK.gateway.
- **password** (Required): Password to connect to the LCN-PCHK. gateway.
- **dim_mode** (Optional): The number of dimming steps for output ports - as configured in the LCN installation. Possible values: [`STEPS50`, `STEPS200`]. Default is `STEPS200`.
- **sk_num_tries** (Optional): The number of attempts to scan for a segment couler. If no segment coupler is present in the LCN installation, this number should be 0. Default is `0`.
- **acknowledge_commands** (Optional): If set to `true`, lcn2mqtt requests acknowledge commands from LCN devices to ensure, the message has been received and processed correctly. Usually only for testing purposes. Will significiantly increase bus traffic Default: `false`

### MQTT parameters

```yaml
# Example configuration entry:
mqtt:
  host: 192.168.1.30
  port: 1883
  username: mqtt_username
  password: mqtt_password
  qos: 0
  base_topic: lcn2mqtt
  transport: tcp
```

**Configuration variables:**
- **host** (Required): The address (IP or DNS hostname) of the MQTT broker.
- **port** (Optional): The port of the MQTT broker. Default is `1883`.
- **username** (Optional): Username to connect to the MQTT broker.
- **password** (Optional): Password to connect to the MQTT broker.
- **qos** (Optional): The MQTT Quality of Service (QoS) level. Default is `0`.
- **base_topic** (Optional): The base topic for all MQTT messages. If multiple lcn2mqtt services are running, this can be used to differnetiate their MQTT messages. Default is `lcn2mqtt`.
- **transport** (Optional): The transport protocol used to connect to the MQTT broker. Accepted values: [`tcp`, `websockets`, `unix`]. Default is `tcp`.
  - `tcp` — standard TCP connection (default).
  - `websockets` — connect via WebSocket, useful when the broker is only reachable via a WebSocket endpoint (e.g. through a reverse proxy).
  - `unix` — connect via a Unix domain socket; set **host** to the socket path in this case.


### Home Assistant Discovery parameters

```yaml
# Example configuration entry:
homeassistant:
  enabled: true
  port: 1883
  username: lcn_username
  password: lcn_password
  qos: 0
  base_topic: lcn2mqtt
```

**Configuration variables:**
- **enabled** (Optional): Enable MQTT discovery messages.
- **prefix** (Optional): The topic prefix for MQTT discovery messages. Default is `homeassistant`.
- **scan_modules** (Optional): Scan for modules on the LCN bus automatically and publish their standard configuration using MQTT discovery messages. Default: `true`


### Devices parameters

The `devices` key holds a map of per-module configuration. Each entry is keyed by the module/group address in the format `<m/g><segment><address>` (zero-padded to 6 digits), e.g.
- `m000007` = module, segment 0, address 7
- `g005010` = group, segment 5, address 10

LCN modules are configured and programmed with the LCN-Pro software. lcn2mqtt cannot read this configuration through the LCN-PCHK gateway, so you need to describe each module's components and their behavior here.

```yaml
# Example configuration entry:
devices:
  m000007:
    output1:
      transition: 2000

    variable3:
      unit: "celsius"

    homeassistant:
      ...
```

#### Outputs:

(applies to: `output1`-`output4`)

- **transition** (Optional): Default transition time in milliseconds for dimming commands sent to this output port.


#### Variable:

(applies to: `variable1`–`variable12`, `setpoint1`, `setpoint2`, and `threshold*` ports)

- **unit** (Optional): Physical unit for the variable value. Accepted values: `celsius`, `kelvin`, `fahrenheit`, `lux_t`, `lux_i`, `meterpersecond`, `percent`, `ppm`, `volt`, `ampere`, `degree`, `native`. Default is `native`.


#### Motor:

(applies to: `motor1`-`motor4`, `motor_outputs`)

- **position_mode** (Optional): The positioning mode for the motor port. Accepted values for `motor1`-`motor4`: `module`, `bs4`, `none`. Accepted values for `motor_outputs`: `module`, `none`. Default is `none`
- **reverse_time** (Optional): The reverse time for the chosen motor. Only applicable for `motor_outputs`. Default is `rt70`


#### Home Assistant Discovery overrides

The `homeassistant` subsection controls which LCN ports are exposed via MQTT Discovery and how they appear in Home Assistant.

The detailed description of the homeassistant key is documented [here](Homeassistant).

**Tips:**

- Use `configuration.yaml` for structural settings (devices, entities) and `.env` for credentials.
- When running with Docker Compose, the `.env` file is passed to the container.
