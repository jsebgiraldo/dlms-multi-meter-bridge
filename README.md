# DLMS Multi-Meter Bridge

A Python service that polls DLMS/COSEM electricity meters over TCP and publishes their readings to ThingsBoard over MQTT. It comes with a REST API and a web dashboard for managing the meters.

## Overview

Electricity meters speak DLMS/COSEM: HDLC framing, an association with a low-level-security (LLS) password, and registers addressed by OBIS codes. IoT platforms such as ThingsBoard expect JSON telemetry over MQTT. This service sits on an edge host next to the meters and does the translation.

It was written for my M.Sc. thesis on an edge-centric IoT architecture for smart metering (AMI). This repository is a snapshot of the `dlms-bridge/` folder of [Tesis-app](https://github.com/jsebgiraldo/Tesis-app), the thesis workspace, taken in November 2025.

Most of the work went into keeping long-running sessions alive. The meter used in the lab often returned malformed or out-of-sequence HDLC frames under continuous polling, so the service watches for these failures, reconnects, and records what went wrong:

- **One worker per meter.** Each meter gets an asyncio worker with its own DLMS session and its own ThingsBoard MQTT client. The client authenticates with the device access token and publishes to `v1/devices/me/telemetry` at QoS 1.
- **Configuration in SQLite.** Meter address, ThingsBoard host/port/token, enabled measurements and sampling interval live in a SQLite database (SQLAlchemy). The service reads them at startup.
- **Recovery logic** (`dlms_multi_meter_bridge.py`):
  - The connection restarts after 15 consecutive HDLC errors, after 10 consecutive empty reads, or after 10 minutes without a valid reading.
  - A healthy session is still renewed every 30 minutes as a precaution.
  - A circuit breaker allows at most 10 reconnections per hour, then pauses for 5 minutes.
  - On a sequence error, the HDLC send/receive counters are reset and the receive buffer is cleared.
  - When a session is closed, the socket is shut with `SO_LINGER` set to 0, so the TCP reset frees the meter's session right away.
- **Diagnostics.** HDLC errors are stored in a `dlms_diagnostics` table and raised as alarms. Every 60 seconds the service writes a status report to the log and stores network counters per meter: MQTT messages and bytes, and host interface rates from `psutil`.
- **Admin tools.** A FastAPI service manages meters, measurements, ThingsBoard settings, alarms and metrics, and can run a TCP port scan for meters. A Streamlit dashboard is built on top of that API.

## Hardware and stack

| Layer | What is used |
|---|---|
| Meter | DLMS/COSEM meter reachable over TCP. Developed against a Microstar meter on port 3333 (client SAP 1, server logical address 0, LLS). |
| Edge host | Linux with systemd, Python 3.12 |
| Platform | ThingsBoard with the MQTT transport enabled |
| Libraries | paho-mqtt, SQLAlchemy/SQLite, FastAPI + Uvicorn, Streamlit + Plotly, psutil |

Measurements known to the poller (`dlms_poller_production.py`):

| Key | OBIS | Quantity |
|---|---|---|
| `voltage_l1` / `voltage_l2` / `voltage_l3` | 1-1:32.7.0 / 1-1:52.7.0 / 1-1:72.7.0 | Instantaneous phase voltage (V) |
| `current_l1` / `current_l2` / `current_l3` | 1-1:31.7.0 / 1-1:51.7.0 / 1-1:71.7.0 | Instantaneous phase current (A) |
| `frequency` | 1-1:14.7.0 | Supply frequency (Hz) |
| `active_power` | 1-1:1.7.0 | Active power import, QI+QIV (W) |
| `active_energy` | 1-1:1.8.0 | Active energy import (Wh) |

## Architecture

```mermaid
flowchart LR
    subgraph METERS["Meters"]
        M1[DLMS meter 1]
        MN[DLMS meter N]
    end
    subgraph EDGEHOST["Edge host"]
        B["dlms_multi_meter_bridge.py<br/>one asyncio worker per meter"]
        DB[("SQLite<br/>data/admin.db")]
        API["Admin API<br/>FastAPI :8000"]
        UI["Dashboard<br/>Streamlit :8501"]
    end
    TB["ThingsBoard<br/>MQTT :1883"]

    M1 -->|HDLC over TCP :3333| B
    MN -->|HDLC over TCP| B
    B -->|MQTT QoS 1, device token| TB
    B <-->|config, alarms, metrics| DB
    API <--> DB
    UI -->|HTTP| API
```

Each worker runs this cycle: connect and associate, read the enabled registers, convert to floats, publish one JSON telemetry message, then sleep for the meter's configured sampling interval. The recovery rules above decide when to tear the session down and start over.

## Getting started

### Prerequisites

- Linux host with Python 3.12 and network access to the meters
- A ThingsBoard instance with MQTT enabled, and one device per meter (each device gives you an access token)
- The low-level DLMS client modules. **These are not in this repository yet** (see [Project status](#project-status)). They are in the `dlms-bridge/` folder of Tesis-app.

### Install

```bash
git clone https://github.com/jsebgiraldo/dlms-multi-meter-bridge.git
cd dlms-multi-meter-bridge
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt -r requirements-admin.txt

# Missing DLMS client modules: copy them from Tesis-app
git clone --depth 1 https://github.com/jsebgiraldo/Tesis-app.git ../Tesis-app
cp ../Tesis-app/dlms-bridge/dlms_reader.py \
   ../Tesis-app/dlms-bridge/dlms_client_robust.py \
   ../Tesis-app/dlms-bridge/dlms_optimized_reader.py .
```

### Configure

Start the admin API and dashboard. `start-admin.sh` creates the virtual environment if needed, initialises `data/admin.db`, starts the API on port 8000 and the dashboard on port 8501:

```bash
./start-admin.sh
```

Register a meter, enable its measurements and attach its ThingsBoard device. You can do this from the dashboard or with the API (interactive docs at `http://localhost:8000/docs`):

```bash
# 1. Register the meter
curl -X POST http://localhost:8000/meters -H 'Content-Type: application/json' \
     -d '{"name": "meter_1", "ip_address": "<meter-ip>", "port": 3333}'

# 2. Enable a measurement (repeat for each one)
curl -X POST http://localhost:8000/meters/1/config -H 'Content-Type: application/json' \
     -d '{"measurement_name": "voltage_l1", "obis_code": "1-1:32.7.0", "sampling_interval": 5.0}'

# 3. Attach the ThingsBoard device
curl -X PUT http://localhost:8000/meters/1/thingsboard -H 'Content-Type: application/json' \
     -d '{"tb_enabled": true, "tb_host": "<thingsboard-host>", "tb_port": 1883, "tb_token": "<device-access-token>"}'
```

To create the ThingsBoard device and get its token through the REST API, run `thingsboard_provisioning.py` with `--host`, `--port`, `--username`, `--password` and `--device-name`. Add `--no-update-config` and the token is printed instead of being written to `mqtt_config.json`.

The meter's LLS password is read from the `DLMS_PASSWORD` environment variable. There is no built-in default, and one value is shared by all meters.

### Run

```bash
export DLMS_PASSWORD='<meter-lls-password>'
python3 dlms_multi_meter_bridge.py --db-path data/admin.db
```

The service loads every meter that has ThingsBoard enabled and at least one enabled measurement, starts one worker per meter and logs a status report every 60 seconds. Stop it with Ctrl+C.

To run the service under systemd, use `service-manager.sh` (`install`, `start`, `stop`, `restart`, `status`, `logs`, `follow`, `stats`, ...). It expects a unit file at `/tmp/dlms-multi-meter.service`. That file is not shipped with the repository; `docs/ARQUITECTURA_SISTEMA.md` shows the unit used during development. Under systemd, set `DLMS_PASSWORD` with an `Environment=` or `EnvironmentFile=` line.

## Usage

| Task | Command or endpoint |
|---|---|
| List meters | `GET /meters` |
| Health of the API and orchestrator | `GET /health` |
| Alarms, filtered by `acknowledged`, `severity`, `meter_id` | `GET /alarms` |
| Network counters | `GET /network_stats`, `GET /meters/{id}/network_stats` |
| Scan an IP range for open DLMS ports (3333, 4059) | `POST /scan/network` |
| Live metrics | WebSocket `/ws/metrics` |
| One-shot health check (database, services, API, meter TCP, MQTT) | `python3 qos_health_check.py` |
| Read the meter directly, without ThingsBoard | `python3 dlms_poller_production.py --host <meter-ip> --port 3333 --password <meter-lls-password> --measurements voltage_l1 current_l1` |
| Unit tests for HDLC framing and parsing | `python3 -m unittest discover -s tests` |

Notes:

- Use the API to configure meters, but use `dlms_multi_meter_bridge.py` to poll them. When the API starts, its orchestrator also tries to launch pollers for meters marked `active`. Two clients that share a device token knock each other off ThingsBoard, which shows up as repeated MQTT disconnects with code 7.
- The API has no authentication, allows any CORS origin and returns device tokens. Keep it on `localhost` or a trusted network.
- `mqtt_config.json`, `start_mqtt_polling.sh` and `auto_provision_and_start.sh` belong to an earlier single-meter version and are not used by the multi-meter service.
- The design notes in `docs/` are in Spanish. [`docs/SOLUCION_HDLC_ERRORS.md`](docs/SOLUCION_HDLC_ERRORS.md) covers the HDLC error analysis behind the recovery logic.

## Project status

What works:

- The multi-meter service, recovery logic, SQLite model, admin API and dashboard are implemented.
- Polling and publishing to ThingsBoard were exercised against a single Microstar meter in the lab.
- The HDLC/DLMS unit tests in `tests/` pass when run against `dlms_reader.py` from Tesis-app.

Known gaps:

- **Not self-contained.** `dlms_reader.py`, `dlms_client_robust.py` and `dlms_optimized_reader.py` are imported but not included. Neither the service nor the tests run until they are copied in.
- The orchestrator behind the API's `start`/`stop`/`restart` endpoints imports `dlms_mqtt_bridge`, a module that exists in neither repository. The same applies to the legacy launch scripts.
- The meter scan only probes TCP ports. Reading model and serial number from the meter is a placeholder.
- The DLMS password comes from a single environment variable rather than per-meter configuration.
- DLMS byte counters exist in the database schema but are not populated yet. Only MQTT and interface counters are recorded.
- Multi-meter operation is implemented but has not been load-tested.

Later work on the bridge, including a ThingsBoard IoT Gateway variant and a supervisor service, continues in [Tesis-app/dlms-bridge](https://github.com/jsebgiraldo/Tesis-app/tree/main/dlms-bridge).

## Repository layout

```
.
├── dlms_multi_meter_bridge.py   # Multi-meter service (asyncio workers, watchdogs, circuit breaker)
├── dlms_poller_production.py    # Per-meter DLMS poller and OBIS table
├── tb_mqtt_client.py            # ThingsBoard MQTT client (paho-mqtt, QoS 1)
├── network_monitor.py           # MQTT and interface counters (psutil)
├── mqtt_publisher.py            # MQTT client with offline buffer (legacy single-meter path)
├── thingsboard_provisioning.py  # Create a ThingsBoard device and fetch its token (REST)
├── provision_device.py          # Device provisioning with provision key/secret
├── qos_health_check.py          # One-shot health check
├── admin/                       # FastAPI API, Streamlit dashboard, SQLAlchemy models, orchestrator, scanner
├── scripts/                     # Diagnostic analysis and log import
├── tests/                       # HDLC/DLMS unit tests (need dlms_reader.py)
├── docs/                        # Design notes and troubleshooting (Spanish)
├── service-manager.sh           # systemd helper
├── start-admin.sh               # Starts API + dashboard
├── requirements.txt             # Service dependencies
└── requirements-admin.txt       # API and dashboard dependencies
```

## License

MIT. See [LICENSE](LICENSE).
