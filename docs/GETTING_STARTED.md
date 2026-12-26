# Getting started, step by step

This guide takes you from a fresh clone to live factory data in your own MQTT client. It covers a local setup on macOS or Linux; [running everything in Docker](#alternative-run-everything-in-docker) is at the end.

How the data flows:

**OPC-UA server → bridge → MQTT broker → Live UNS View, MQTTX and other clients**

The OPC-UA server holds the simulated values. The bridge reads them and publishes them to the broker. Viewers only ever talk to the broker.

## What you need

| Tool | Version | Check with |
|---|---|---|
| Python | 3.10 or newer (3.12 tested) | `python3 --version` |
| Node.js | 20.19 or newer (24 tested) | `node --version` |
| Docker Desktop | Running | `docker ps` |

If your Python is too old, [uv](https://docs.astral.sh/uv/) can install a newer one without admin rights: `uv python install 3.12`. Then use `python3.12` in place of `python3` in step 2.

## Set up (once)

Run every command from the project folder.

**1. Get the project**

```bash
git clone https://github.com/zhd204/UNS-Design-Studio.git
```
```bash
cd UNS-Design-Studio
```

**2. Install the Python packages**

A virtual environment (`.venv`) keeps this project's packages separate from your other projects.

```bash
python3 -m venv .venv
```
```bash
source .venv/bin/activate
```
```bash
pip install -r requirements.txt
```

**3. Build the web interface**

The dashboard is a React app. Until it is built, the main page returns Not Found.

```bash
cd ui
```
```bash
npm ci
```
```bash
npm run build
```
```bash
cd ..
```

`ls static/spa` should now show `index.html` and an `assets` folder. Avoid `npm audit fix --force`: it can install major versions that break the build.

**4. Create the MQTT broker**

This is one long line. If it splits when you paste it, join it in a text editor first.

```bash
docker run -d --name mosquitto -p 127.0.0.1:1883:1883 -p 127.0.0.1:8083:8083 -v "$PWD/.devcontainer/mosquitto.conf:/mosquitto/config/mosquitto.conf:ro" eclipse-mosquitto:2
```

`docker ps` should list `mosquitto` as `Up`. The broker has no password, so `127.0.0.1` limits it to this computer. Ports 1883 and 8083 are for MQTT programs and are not web pages.

## Run it

**1. Start the app**

```bash
python app.py
```

The window stays busy while the app runs. Open **http://localhost:5000** and follow or skip the tour.

The dashboard has no login by default, and other devices on your network can reach it. To add one, start the app like this instead:

```bash
UDS_ADMIN_USERNAME=admin UDS_ADMIN_PASSWORD='choose-one' python app.py
```

**2. Start the factory**

On **UNS Simulation Publisher**, use the toolbar in this order:

1. **OPC-UA**: starts the server that holds the values.
2. **Simulation paused**: click it so it says **Simulation running**.
3. **Bridge**: starts publishing to the broker.

**3. Check that data is flowing**

In a second terminal:

```bash
docker exec mosquitto mosquitto_sub -t '#' -v -C 5
```

This prints five messages. Each has a topic (the address of one measurement) and a JSON payload with its value, timestamp and quality code (192 means good).

**4. Watch it in the browser**

Open **Live UNS View** and click **Connect**.

## Connect your own MQTT client

Settings for MQTTX, MQTT Explorer or similar, running on the same computer:

| Setting | Value |
|---|---|
| Host | `localhost` |
| Port | `1883` |
| TLS, username, password | Off or blank |
| Client ID | Any name no other client is using |

Connect first, then subscribe to `#` for everything, or to one branch such as `Vault-Tec_Industries/#`. Leave **Last-Will Topic** empty: a wildcard there makes the broker drop the connection.

## Load a different factory

1. In **Data Model Designer**, click **Export** to keep a copy of the current model.
2. Click **Import → Browse…** and choose a file from `example_UNS_jsons_to_import/`. `Cleanflow_Water_Treatment.json` is a small one.
3. Click **Import (replace)**. The label changes to **● Unsaved**.
4. Click **Save**. The OPC-UA server restarts with the new model.
5. Start the simulation again if it is paused, and subscribe to the new company name, such as `Cleanflow_Water/#`.

## Add your own measurement

1. In **Data Model Designer**, select a machine such as `intake-pump-01` and open its **Tags** tab.
2. Click **Add tag** and fill in the row, for example `vibration`, `Float`, `mm/s`.
3. Under **Simulation**, click **— set profile**, choose **Vibration (mm/s)**, and save that window.
4. Click the main **Save** button, then start the simulation again if it is paused.

The new topic appears under any wildcard subscription that covers the machine.

## Stop and start again

To stop, switch off **Bridge**, the simulation and **OPC-UA**, press **Ctrl+C** in the app's terminal, then run:

```bash
docker stop mosquitto
```

To start again later:

```bash
source .venv/bin/activate
```
```bash
docker start mosquitto
```
```bash
python app.py
```

The app saves its state in the project folder, so Git will show changes to files such as `uns_config.json` and `sim_state.json`. Commit them only if you want them to become the defaults.

## See which program is using a port

Two programs on the same computer can't use the same port. If the app stops with `Address already in use`, something already has it, often a copy of the app that is still running.

| Port | Used by |
|---|---|
| 5000 | Dashboard |
| 4840 | OPC-UA server |
| 9999 | Fault injection |
| 1883, 8083 | MQTT broker |
| 4841 and up | PLC simulators, if you create any |

**1. Find the program.** This checks one port:

```bash
lsof -nP -iTCP:5000 -sTCP:LISTEN
```

This checks all of them:

```bash
lsof -nP -iTCP:5000,4840,9999,1883,8083,4841 -sTCP:LISTEN
```

No output means the ports are free. Otherwise, `COMMAND` is the program and `PID` is its process ID. The broker's ports are listed under Docker's name, not `mosquitto`.

**2. Check what it is,** using the number you found in place of `PID`:

```bash
ps -o pid,stat,command -p PID
```

**3. If it is an old copy of this app** (`python app.py`), ask it to quit:

```bash
kill PID
```

If `STAT` starts with `T`, the app was paused with **Ctrl+Z**, so wake it up to let it quit:

```bash
kill -CONT PID
```

The PID changes each time the app starts, so look it up again every time. To avoid this, stop the app with **Ctrl+C**. If you press **Ctrl+Z** by accident, type `fg` and then press **Ctrl+C**.

## Troubleshooting

| Problem | Fix |
|---|---|
| `command not found: docker` on a Mac, though Docker Desktop is installed | Run `export PATH="$PATH:$HOME/.docker/bin"`. Add the same line to `~/.zshrc` to keep it. |
| `Cannot connect to the Docker daemon` | Open Docker Desktop and wait until it is ready. |
| The container name `mosquitto` is already in use | It already exists: `docker start mosquitto`. |
| `Address already in use` | [Find what is using the port](#see-which-program-is-using-a-port), often an old copy of the app. |
| `http://localhost:5000` says Not Found | Build the web interface (setup step 3). |
| OPC-UA stops with `value is already a Variant` | `asyncua` 3 is installed. Run `pip install -r requirements.txt` again. |
| `cryptography` fails to build on an Intel Mac | Use this repository's `requirements.txt`, which selects a version with a prebuilt package. |
| MQTT client keeps reconnecting | Clear **Last-Will Topic**, turn TLS off, and use a unique client ID. |
| **Save** is greyed out after an import | Click **Import (replace)** in the import window first. |
| Bridge is on, but there are no messages | Check that the simulation is running and `mosquitto` is `Up`. |

## Alternative: run everything in Docker

This needs only Docker (with Compose 2.24.4 or newer), not Python or Node.js. The standard Compose file has no broker, so create `docker-compose.override.yml` in the project folder. Compose picks it up automatically, and Git ignores it.

```yaml
services:
  uns-simulator:
    ports: !override
      - "127.0.0.1:5000:5000"
      - "127.0.0.1:4840:4840"
      - "127.0.0.1:9999:9999"
      - "127.0.0.1:1883:1883"
  mosquitto:
    image: eclipse-mosquitto:2
    container_name: uns-mosquitto
    restart: unless-stopped
    # Share the app's network, so its default broker address (localhost) works.
    network_mode: "service:uns-simulator"
    volumes:
      - ./.devcontainer/mosquitto.conf:/mosquitto/config/mosquitto.conf:ro
```

If you also use the local setup, stop its app and broker first, because both use the same ports.

```bash
docker compose up -d --build
```

Then open **http://localhost:5000** and continue from [Start the factory](#run-it). In the commands above, the broker is called `uns-mosquitto` instead of `mosquitto`.

- Stop and keep your work: `docker compose down`
- Stop and erase everything: `docker compose down -v`
