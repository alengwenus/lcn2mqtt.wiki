# Installation

lcn2mqtt supports multiple installation methods: as a Docker container (recommended), as a Portainer stack, or as a local Python package. Docker and Portainer both require no Python environment on the host; the local installation is intended for development.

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
LCN2MQTT__MQTT__USERNAME=mqttuser
LCN2MQTT__MQTT__PASSWORD=mqttpassword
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

## Portainer

If you are already running [Portainer](https://www.portainer.io/) (≥ 2.28.0), you can deploy lcn2mqtt directly from the Git repository as a stack. Portainer handles building the image, managing the container lifecycle, and can automatically redeploy on new versions.

### 1. Create a new stack

In Portainer, go to **Stacks → Add stack** and choose **Repository** as the build method.

| Field | Value |
|-------|-------|
| Repository URL | `https://github.com/alengwenus/lcn2mqtt.git` |
| Repository reference | `refs/heads/main` for the latest stable version<br>`refs/heads/dev` for the bleeding edge |
| Compose path | `compose.yaml` |

### 2. Set environment variables

Scroll down to the **Environment variables** section and add the required values as described in the [configuration section](Configuration).
Portainer passes these variables to the container via its built-in env injection, which is picked up by the `compose.yaml`.

To use the configuration via `configuration.yaml`, you need to place the file into a folder on the host system. Set the path (without the filename) by adding the following environment variable to the stack.

```dotenv
LCN2MQTT__CONFIG_PATH=/path/to/config
```

### 3. Deploy

Click **Deploy the stack**. Portainer builds the image from the repository and starts the container.

### Updating

Enable **GitOps updates** in the stack settings to let Portainer automatically redeploy when new commits are pushed to the repository. Alternatively, trigger a manual redeploy from the stack detail page.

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

### 3. Activate the virtual environment

```bash
source .venv/bin/activate
```

### 4. Configure

Either create a `data/configuration.yaml` (see [Configuration](Configuration)) or supply the required settings via environment variables.

Alternatively, place the variables in a `.env` file in the project root — it is loaded automatically.

### 5. Run

```bash
lcn2mqtt
```
