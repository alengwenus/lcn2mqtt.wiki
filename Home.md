# lcn2mqtt

> An asynchronous bridge connecting LCN (Local Control Network) to MQTT, with native Home Assistant MQTT Discovery support.

[![GitHub](https://img.shields.io/badge/GitHub-lcn2mqtt-blue?logo=github)](https://github.com/alengwenus/lcn2mqtt)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/alengwenus/lcn2mqtt/blob/main/LICENSE.md)

---

## Features

- **Bidirectional** — synchronises LCN device states to MQTT and routes MQTT commands back to LCN
- **Home Assistant MQTT Discovery** — automatic device and entity discovery without manual HA configuration
- **Comprehensive LCN support** — outputs (dimmable), relays, LEDs, binary sensors, variables, setpoints, thresholds, and motor/blind controls
- **All major HA entity types** — `light`, `switch`, `sensor`, `binary_sensor`, `number`, `select`, `cover`, `climate`
- **Flexible configuration** — YAML file plus environment variable overrides; sensitive credentials via `.env` file
- **Docker-ready** — multi-stage Dockerfile and `compose.yaml` included for zero-configuration deployment
- **Pure asyncio** — single-process, non-blocking architecture built on `pypck` and `aiomqtt`
- **MIT licensed** — open-source

---

## Documentation

| Chapter | Description |
|---------|-------------|
| [Introduction](Introduction) | About lcn2mqtt, quick start, contact & support |
| [Installation](Installation) | Prerequisites, Docker deployment, local Python setup |
| [Configuration](Configuration) | `configuration.yaml` reference, environment variables, `.env` file |
| [MQTT Discovery](MQTT-Discovery) | Home Assistant MQTT Discovery setup and entity configuration |

