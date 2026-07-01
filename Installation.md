# Installation

## Prerequisites

| Requirement | Notes |
|-------------|-------|
| **LCN-PCHK gateway** | Provides TCP/IP access to the LCN bus. Required. |
| **MQTT broker** | e.g. [Mosquitto](https://mosquitto.org/). Required. |
| **Docker** ≥ 24 | For the recommended Docker deployment. |
| **Python** ≥ 3.13 | For a local installation without Docker. |

---

## Docker (recommended)

### 1. Clone the repository

```bash
git clone https://github.com/alengwenus/lcn2mqtt.git
cd lcn2mqtt
```

### 2. Create a `.env` file

The container reads all credentials from the `.env` file in the project root.
Create it from the template below and fill in your values:

```dotenv
# LCN-PCHK gateway
LCN2MQTT__LCN__HOST=192.168.1.10
LCN2MQTT__LCN__PORT=4114
LCN2MQTT__LCN__USERNAME=admin
LCN2MQTT__LCN__PASSWORD=secret

# MQTT broker
LCN2MQTT__MQTT__HOST=192.168.1.20
LCN2MQTT__MQTT__PORT=1883
# LCN2MQTT__MQTT__USERNAME=mqttuser
# LCN2MQTT__MQTT__PASSWORD=mqttpassword
```

> You can also place your full device configuration in `data/configuration.yaml` instead of (or alongside) the `.env` file. See [Configuration](Configuration) for details.

### 3. Build and start the container

```bash
docker compose up -d
```

### 4. View logs

```bash
docker compose logs -f lcn2mqtt
```

### Restart policy

The `compose.yaml` uses `restart: unless-stopped`, so the container restarts automatically after system reboots or unexpected exits.

### Updating

```bash
git pull
docker compose build
docker compose up -d
```

---

## Local Python installation

Use this approach for development or if you prefer to run without Docker.

### 1. Clone the repository

```bash
git clone https://github.com/alengwenus/lcn2mqtt.git
cd lcn2mqtt
```

### 2. Install dependencies

**With [uv](https://github.com/astral-sh/uv) (recommended):**

```bash
uv sync
```

**With pip:**

```bash
pip install -e .
```

### 3. Configure

Either create a `data/configuration.yaml` (see [Configuration](Configuration)) or supply the required settings via environment variables:

```bash
export LCN2MQTT__LCN__HOST=192.168.1.10
export LCN2MQTT__LCN__USERNAME=admin
export LCN2MQTT__LCN__PASSWORD=secret
export LCN2MQTT__MQTT__HOST=192.168.1.20
```

Alternatively, place the variables in a `.env` file in the project root — it is loaded automatically:

```dotenv
LCN2MQTT__LCN__HOST=192.168.1.10
LCN2MQTT__LCN__USERNAME=admin
LCN2MQTT__LCN__PASSWORD=secret
LCN2MQTT__MQTT__HOST=192.168.1.20
```

### 4. Run

```bash
python -m lcn2mqtt
```
