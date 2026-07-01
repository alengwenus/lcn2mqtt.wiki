# Introduction

## About

**lcn2mqtt** is an asynchronous bridge that connects an [LCN (Local Control Network)](https://www.lcn.eu) bus to an MQTT broker.

LCN is a building-automation protocol used to control lighting, blinds, heating, and sensors. Because LCN operates over its own proprietary bus — accessed via an **LCN-PCHK** gateway — integrating it with modern home-automation platforms like Home Assistant requires a translation layer. lcn2mqtt provides that layer.

### How it works

```
LCN Bus  ←→  LCN-PCHK Gateway  ←→  lcn2mqtt  ←→  MQTT Broker  ←→  Home Assistant
```

- LCN device state changes (outputs, relays, sensors …) are immediately published as retained MQTT messages.
- Commands published to MQTT command topics are forwarded to the corresponding LCN device.
- When Home Assistant MQTT Discovery is enabled, lcn2mqtt publishes structured discovery payloads so devices appear in HA automatically — no manual YAML required.

---

## Quick Start

The fastest way to get started is with Docker. You only need to supply credentials for your LCN-PCHK gateway and your MQTT broker.

**1. Clone the repository**

```bash
git clone https://github.com/alengwenus/lcn2mqtt.git
cd lcn2mqtt
```

**2. Create a minimal `.env` file**

```dotenv
LCN2MQTT__LCN__HOST=192.168.1.10
LCN2MQTT__LCN__USERNAME=admin
LCN2MQTT__LCN__PASSWORD=secret
LCN2MQTT__MQTT__HOST=192.168.1.20
```

**3. Start the bridge**

```bash
docker compose up -d
```

**4. Check the logs**

```bash
docker compose logs -f lcn2mqtt
```

That's it. lcn2mqtt connects to LCN-PCHK, subscribes to MQTT, and starts routing messages.

> For a full walkthrough — including local Python setup and all configuration options — see the [Installation](Installation) and [Configuration](Configuration) pages.

---

## Contact & Support

- **Bug reports and feature requests:** [GitHub Issues](https://github.com/alengwenus/lcn2mqtt/issues)
- **Source code:** [github.com/alengwenus/lcn2mqtt](https://github.com/alengwenus/lcn2mqtt)
