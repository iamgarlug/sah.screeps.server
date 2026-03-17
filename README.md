# sah.screeps.server

Private [Screeps](https://screeps.com) server for local development and bot testing.

---

## Table of Contents

1. [What Is This?](#1-what-is-this)
2. [Quick Start](#2-quick-start)
3. [Requirements](#3-requirements)
4. [Key Documents](#4-key-documents)
5. [Portability](#5-portability)
6. [Security](#6-security)
7. [References](#7-references)

---

## 1. What Is This?

This repository defines a fully self-hosted Screeps game server stack using Docker Compose.
It runs entirely on your local machine and is accessible to any computer on your LAN.

### Stack

| Service | Image | Purpose |
|---|---|---|
| `screeps-server` | [screepers/screeps-launcher](https://github.com/screepers/screeps-launcher) | Screeps game server |
| `influxdb` | [influxdb:1.8](https://hub.docker.com/_/influxdb) | Time-series telemetry storage |
| `grafana` | [grafana/grafana](https://hub.docker.com/r/grafana/grafana) | Dashboard UI |
| `screeps-grafana`* | [screepers/screeps-grafana](https://github.com/screepers/screeps-grafana) | Stats bridge (game → InfluxDB) |

*screeps-grafana is defined in `docker-compose.yml` but commented out pending a one-time clone step. See [DASHBOARD.md](DASHBOARD.md).

---

## 2. Quick Start

```bash
# 1. Copy and fill in secrets
cp .env.sample .env
cp config/config.yml.sample config/config.yml

# Edit both files — set LAN_IP, STEAM_API_KEY, passwords

# 2. Start the stack
docker compose up -d

# 3. Verify all services are running
docker compose ps
```

- Game server: `http://<LAN_IP>:21025`
- Grafana dashboard: `http://<LAN_IP>:3000`

Full instructions: **[SETUP.md](SETUP.md)**

---

## 3. Requirements

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows)
- A Steam account (for the free Steam API key — no game purchase needed to *run* the server)
- Screeps owned on Steam (required to *connect* with the game client)
- A Screeps bot codebase to deploy via `npm run push-pserver` (see [SETUP.md §8](SETUP.md#8-deploy-a-bot-cli))

---

## 4. Key Documents

| Document | Purpose |
|---|---|
| [SETUP.md](SETUP.md) | Full setup, first-run, bot deployment, security hardening, portability |
| [MONITORING.md](MONITORING.md) | Server API, auth, endpoints, WebSocket subscriptions, Memory.stats |
| [DASHBOARD.md](DASHBOARD.md) | Grafana dashboard setup, custom metrics, A/B testing |

---

## 5. Portability

The entire server state lives in Docker named volumes (`screeps-data`, `influxdb-data`, `grafana-data`).
To move to a new machine: export volumes, copy this repository, import volumes, update `LAN_IP` in `.env`.
See [SETUP.md §10](SETUP.md#10-portability-moving-to-a-new-machine) for exact commands.

---

## 6. Security

All ports are bound to `LAN_IP` (set in `.env`) — they are not reachable from the internet as long as:
1. `LAN_IP` is your private network address (e.g. `192.168.x.x`)
2. Your router does **not** forward ports 21025, 3000, or 8086
3. Windows Defender Firewall rules are applied (see [SETUP.md §9](SETUP.md#9-network-security-hardening))

---

## 7. References

| Resource | URL |
|---|---|
| screepers/screeps-launcher | https://github.com/screepers/screeps-launcher |
| screepers/screeps-grafana | https://github.com/screepers/screeps-grafana |
| Screeps official server (npm) | https://github.com/screeps/screeps |
| Screeps API documentation | https://docs.screeps.com/api/ |
| Steam API key (free) | https://steamcommunity.com/dev/apikey |
| InfluxDB 1.8 docs | https://docs.influxdata.com/influxdb/v1/ |
| Grafana provisioning docs | https://grafana.com/docs/grafana/latest/administration/provisioning/ |
