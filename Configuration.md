# Configuration

## Configuration loading order

Settings are loaded in the following priority order (highest wins):

1. **Environment variables** (e.g. `LCN2MQTT__LCN__HOST=...`)
2. **`.env` file** in the working directory
3. **`data/configuration.yaml`**

This means you can keep structural settings in `configuration.yaml` and override credentials via environment variables or the `.env` file without touching the YAML.

---

## `configuration.yaml` reference

The file lives at `data/configuration.yaml` relative to the working directory.
All keys are optional unless marked **(required)**.

```yaml
# MQTT topic prefix — used as the base for all published topics.
# Default: "lcn2mqtt"
identifier: "lcn2mqtt"

# Logging verbosity: DEBUG, INFO, WARNING, ERROR
# Default: "INFO"
log_level: "INFO"

# ── LCN-PCHK gateway ────────────────────────────────────────────────────────
lcn:
  host: "192.168.1.10"        # (required) Hostname or IP of the LCN-PCHK gateway
  port: 4114                  # Default: 4114
  username: "admin"           # (required)
  password: "secret"          # (required)
  dim_mode: "STEPS200"        # Dimming resolution: STEPS50 or STEPS200. Default: STEPS200
  sk_num_tries: 0             # Number of segment coupler scan retries. Default: 0
  acknowledge_commands: false  # Request acknowledgement for sent commands. Default: false

# ── MQTT broker ──────────────────────────────────────────────────────────────
mqtt:
  host: "192.168.1.20"        # (required) Hostname or IP of the MQTT broker
  port: 1883                  # Default: 1883
  username: null              # Optional
  password: null              # Optional
  qos: 0                      # MQTT QoS level (0, 1 or 2). Default: 0

# ── Home Assistant MQTT Discovery ────────────────────────────────────────────
homeassistant:
  enabled: false              # Enable HA MQTT Discovery. Default: false
  prefix: "homeassistant"     # HA discovery topic prefix. Default: "homeassistant"
  scan_modules: true          # Scan the LCN bus for modules on startup. Default: true

# ── Per-device configuration ─────────────────────────────────────────────────
# Key format: m<segment><address>  (e.g. m000007 = segment 0, address 7)
devices:
  m000007:
    # Output overrides
    output1:
      transition: 2000        # Default transition time in milliseconds

    # Variable unit overrides (celsius, fahrenheit, lux, percent, native, …)
    variable3:
      unit: "celsius"
    setpoint1:
      unit: "celsius"

    # HA discovery for this module
    homeassistant:
      # Which LCN ports to auto-expose. Supports wildcards.
      # Default when omitted: output1, output2, relay1–relay8
      include: ["output*", "relay*", "variable1"]
      # Ports to exclude from the include set. Supports wildcards.
      exclude: ["relay5", "relay6", "relay7", "relay8"]

      # Manually defined entities (supplement or override auto-exposed ones)
      lights:
        living_room:
          name: "Living Room Light"
          target: "output1"         # output1–output4

      switches:
        kitchen_socket:
          name: "Kitchen Socket"
          target: "relay3"          # relay1–relay8

      sensors:
        temperature:
          name: "Temperature"
          source: "variable3"       # variable1–12, setpoint1–2, threshold*, led1–12

      binary_sensors:
        window_contact:
          name: "Window Contact"
          source: "binsensor1"      # binsensor1–binsensor8

      numbers:
        heating_setpoint:
          name: "Heating Setpoint"
          target: "setpoint1"       # variable1–12, setpoint1–2, threshold*

      selects:
        status_led:
          name: "Status LED"
          target: "led1"            # led1–led12

      covers:
        living_room_blind:
          name: "Living Room Blind"
          target: "motor1"          # motor1–motor4

      climates:
        thermostat:
          name: "Thermostat"
          temperature: "r1varsetpoint"      # setpoint: r1varsetpoint or r2varsetpoint
          current_temperature: "variable3"  # variable: variable1–variable12
```

---

## Environment variables

All settings from `configuration.yaml` can be set or overridden via environment variables.
The prefix is `LCN2MQTT__` and nested keys are separated by `__` (double underscore).

| Variable | Default | Description |
|----------|---------|-------------|
| `LCN2MQTT__IDENTIFIER` | `lcn2mqtt` | MQTT topic prefix |
| `LCN2MQTT__LOG_LEVEL` | `INFO` | Log level |
| `LCN2MQTT__LCN__HOST` | — | LCN-PCHK hostname / IP **(required)** |
| `LCN2MQTT__LCN__PORT` | `4114` | LCN-PCHK port |
| `LCN2MQTT__LCN__USERNAME` | — | LCN-PCHK username **(required)** |
| `LCN2MQTT__LCN__PASSWORD` | — | LCN-PCHK password **(required)** |
| `LCN2MQTT__LCN__DIM_MODE` | `STEPS200` | Dimming resolution (`STEPS50` or `STEPS200`) |
| `LCN2MQTT__LCN__SK_NUM_TRIES` | `0` | Segment coupler scan retries |
| `LCN2MQTT__LCN__ACKNOWLEDGE_COMMANDS` | `false` | Request command acknowledgement |
| `LCN2MQTT__MQTT__HOST` | — | MQTT broker hostname / IP **(required)** |
| `LCN2MQTT__MQTT__PORT` | `1883` | MQTT broker port |
| `LCN2MQTT__MQTT__USERNAME` | — | MQTT username |
| `LCN2MQTT__MQTT__PASSWORD` | — | MQTT password |
| `LCN2MQTT__MQTT__QOS` | `0` | MQTT QoS level |
| `LCN2MQTT__HOMEASSISTANT__ENABLED` | `false` | Enable HA MQTT Discovery |
| `LCN2MQTT__HOMEASSISTANT__PREFIX` | `homeassistant` | HA discovery prefix |
| `LCN2MQTT__HOMEASSISTANT__SCAN_MODULES` | `true` | Scan LCN bus on startup |

> Complex settings such as per-device config and entity definitions are best expressed in `configuration.yaml`, however they can be set via environment variables.

---

## `.env` file

lcn2mqtt automatically loads a `.env` file from the working directory (or the project root when using Docker). This is the recommended way to supply secrets without embedding them in `configuration.yaml` or the shell environment.

**Example `.env`:**

```dotenv
LCN2MQTT__LCN__HOST=192.168.1.10
LCN2MQTT__LCN__USERNAME=admin
LCN2MQTT__LCN__PASSWORD=s3cret!
LCN2MQTT__MQTT__HOST=192.168.1.20
LCN2MQTT__MQTT__USERNAME=mqttuser
LCN2MQTT__MQTT__PASSWORD=mqttpass
```

**Tips:**

- Keep `.env` out of version control.
- Use `configuration.yaml` for structural settings (devices, entities) and `.env` for credentials.
- When running with Docker Compose, the `.env` file is passed to the container via `env_file: .env` in `compose.yaml`.
