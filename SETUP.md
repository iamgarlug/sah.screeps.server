# SETUP.md — Private Screeps Server Setup Guide

Complete instructions for setting up, running, securing, and maintaining the private Screeps server stack.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Getting This Repository](#2-getting-this-repository)
3. [Configure Environment Variables](#3-configure-environment-variables)
4. [Configure the Screeps Server](#4-configure-the-screeps-server)
5. [Start the Stack](#5-start-the-stack)
6. [First-Run: Initialize the World](#6-first-run-initialize-the-world)
7. [Connect the Game Client](#7-connect-the-game-client)
8. [Deploying a Bot (Out of Scope)](#8-deploying-a-bot-out-of-scope)
9. [Network Security Hardening](#9-network-security-hardening)
10. [Portability: Moving to a New Machine](#10-portability-moving-to-a-new-machine)
11. [Backup and Restore](#11-backup-and-restore)
12. [Stopping and Removing the Stack](#12-stopping-and-removing-the-stack)
13. [References](#13-references)

---

## 1. Prerequisites

### Required

| Requirement | Notes | Link |
|---|---|---|
| **Docker Desktop** | Includes Docker Compose. Install and start it before proceeding. | https://www.docker.com/products/docker-desktop/ |
| **Git** | To clone this repository. | https://git-scm.com |
| **Steam account** | Free. Required to obtain a Steam API key for the server. No game purchase needed just to *run* the server. | https://store.steampowered.com/join/ |
| **Free Steam API key** | Register any domain (e.g. `localhost`). The key is free and instant. | https://steamcommunity.com/dev/apikey |

### Required to Connect with the Game Client

| Requirement | Notes |
|---|---|
| **Screeps owned on Steam** | Needed only if you want to connect with the official Screeps game client (the in-browser UI). This is an architectural limitation of Screeps: Steam authenticates all player logins, even on private servers. |

### Optional (for bot deployment)

| Requirement | Notes |
|---|---|
| **Node.js 18+** | Needed to run `npm run push-pserver` from your bot workspace. |

---

## 2. Getting This Repository

```bash
git clone https://github.com/iamgarlug/sah.screeps.server.git
cd sah.screeps.server
```

If you already have the files locally, just `cd` into the directory.

---

## 3. Configure Environment Variables

The `.env` file contains all secrets and machine-specific settings. It is gitignored and never committed.

```bash
cp .env.sample .env
```

Open `.env` in a text editor and fill in every value:

### Finding Your LAN IP

On Windows, open a terminal and run:

```
ipconfig
```

Look for the **IPv4 Address** under your active network adapter (usually `Ethernet adapter` or `Wi-Fi`).
It will be something like `192.168.1.100`. Set `LAN_IP` to this value.

> **Important:** Use your LAN IP, not `127.0.0.1` (loopback) and not `0.0.0.0` (all interfaces).
> Using your LAN IP ensures the server is reachable from other machines on your network while
> remaining unreachable from the internet.

### Getting Your Free Steam API Key

1. Go to https://steamcommunity.com/dev/apikey
2. Log in with any Steam account (free account is sufficient)
3. Enter any domain name (e.g. `localhost`) — it doesn't matter for private server use
4. Click **Register** and copy the key
5. Paste it into `config/config.yml` as the `steamKey` value (and optionally into `.env` as `STEAM_API_KEY` for reference)

### Setting Passwords

Choose strong passwords for all of the following:
- `SERVER_PASSWORD` — required by game clients to connect
- `INFLUXDB_ADMIN_PASSWORD`, `INFLUXDB_USER_PASSWORD` — InfluxDB auth
- `GRAFANA_ADMIN_PASSWORD` — Grafana UI login

---

## 4. Configure the Screeps Server

The screeps-launcher reads `config/config.yml` for server settings and mod list.

```bash
cp config/config.yml.sample config/config.yml
```

Open `config/config.yml` and fill in:
- `steamKey` — your free Steam API key
- `server.password` — your server password (same value as `SERVER_PASSWORD` in `.env`)

The default `config.yml.sample` includes `screepsmod-auth` and `screepsmod-admin-utils`, which are
recommended for enabling CLI-based bot deployment and API access respectively.

> **Reference:** https://github.com/screepers/screeps-launcher — full config.yml documentation

---

## 5. Start the Stack

```bash
# Start all services in the background
docker compose up -d

# Verify all services started
docker compose ps

# View logs (follow mode; Ctrl+C to exit)
docker compose logs -f

# View logs for a single service
docker compose logs -f screeps-server
```

Expected output from `docker compose ps`:
```
NAME                    STATUS          PORTS
screeps-grafana-ui      running         ...3000/tcp
screeps-influxdb        running         ...8086/tcp
screeps-server          running         ...21025/tcp, ...21026/tcp
```

The first startup takes 1–3 minutes while screeps-launcher downloads modules and mods.
Watch `docker compose logs -f screeps-server` until you see a message indicating the server is ready.

---

## 6. First-Run: Initialize the World

Two things must happen on first run: the game world must be initialized, and each player who
wants to deploy code via the CLI must set a per-account password.

### Step 1 — Initialize the game world (required)

Without this step the server has no rooms, terrain, or functional world.

```bash
# Open a shell inside the screeps-server container
docker exec -it screeps-server sh

# Start the screeps-launcher CLI
# (2>/dev/null suppresses timestamp noise from the Go logger)
screeps-launcher cli 2>/dev/null
```

At the CLI prompt, run:

```
> system.resetAllData()
```

This creates the initial world structure. Exit the CLI and restart the server:

```bash
exit   # exit the container shell
docker compose restart screeps-server
```

> **Reference:** screeps-launcher CLI documentation — https://github.com/screepers/screeps-launcher
>
> **Screeps Wiki:** Private Server Common Tasks — https://wiki.screepspl.us/index.php/Private_Server_Common_Tasks

### Step 2 — Set a per-account password for bot deployment (optional but recommended)

Player accounts are created automatically when a player first logs in via Steam (see §7).
No manual account creation is needed for game play.

However, if you want to deploy bot code from the command line (`npm run push-pserver`),
the Screeps CLI needs a username and password to authenticate. The `screepsmod-auth` mod
(included in `config.yml.sample`) adds this capability and also provides a web UI for
setting per-account passwords.

After connecting via Steam at least once (§7) so your account exists:

**Option A — Web UI** (easiest):
1. Navigate to `http://<LAN_IP>:21025/authmod/password/`
2. Log in with Steam
3. Set a password for your account

> **Security:** The password you set here is stored on this server and used only for Screeps API
> access. It must be **different from your Steam account password**. Use a unique password you do
> not use elsewhere.

**Option B — Server CLI**:
```bash
docker exec -it screeps-server sh
screeps-launcher cli
```
```
> setPassword('YourSteamUsername', 'YourChosenPassword')
```

This password goes into `screeps.json` in your bot workspace (see §8).
It is **not** the same as the server connection password in `config.yml`.

> **Note:** Each player who wants to deploy code sets their own password independently.
> Multiple players can have accounts on the same server — each with their own username
> and optional per-account password.

---

## 7. Connect the Game Client

> **Requires:** Screeps owned on Steam.

1. Open **Steam** → **Library** → **Screeps** → **Play**
2. In the Screeps main menu, click **Private Servers**
3. Enter your server address: `<LAN_IP>:21025` (e.g. `192.168.1.100:21025`)
4. When prompted, enter the server password (`SERVER_PASSWORD` from your `.env` / `config.yml`)

Your Steam account is used to authenticate automatically. On your **first connection**, a new game
account is created using your Steam username — no registration form is shown.

From any other machine on your LAN, use the same IP and server password from that machine's Steam client.

> **Multiple players:** Each person connects the same way with their own Steam account.
> Each gets a separate game account. The server is fully multiplayer.

> **The server password and your game account password are different things:**
> - **Server password** (`config.yml server.password`) — the key that lets anyone join this server.
>   Entered once per client in the Steam Private Servers tab.
> - **Account password** (set in §6 Step 2) — used only for CLI bot deployment. Not needed to play.

---

## 8. Deploying a Bot (Out of Scope)

Writing and deploying bot code to this server is outside the scope of this repository.
The steps depend on your bot project's toolchain.

**What this server provides for bot deployment:**
- An HTTP endpoint at `http://<LAN_IP>:21025` that accepts the standard Screeps code upload API
- `screepsmod-auth` (included in `config.yml.sample`), which enables username/password
  authentication for the Screeps CLI — required before any code can be pushed
- A per-account password set in §6 Step 2, which your bot project uses to authenticate

**Resources for setting up and deploying a bot:**

| Resource | URL | Notes |
|---|---|---|
| screepsmod-auth | https://github.com/ScreepsMods/screepsmod-auth | Authentication mod enabling CLI push to private servers |
| Screeps TypeScript Starter | https://github.com/screepers/screeps-typescript-starter | Reference bot project with private server deploy config |
| Screeps TypeScript Starter: Deploying | https://screepers.gitbook.io/screeps-typescript-starter/getting-started/deploying | Step-by-step deploy config for private servers |
| Private Server Bot Development | https://wiki.screepspl.us/index.php/Private_Server_Bot_Development | Screeps Wiki: connecting a bot project to a private server |
| Screeps CLI (`screeps-api`) | https://github.com/screepers/node-screeps-api | Underlying CLI used by most bot build tools |

---

## 9. Network Security Hardening

The docker-compose.yml already binds all ports to `LAN_IP`, which prevents internet access.
These additional Windows Firewall rules add defense-in-depth.

### Apply Windows Defender Firewall Rules

Open **PowerShell as Administrator** and run:

```powershell
# Block inbound to Screeps server port from outside your LAN
New-NetFirewallRule -DisplayName "Block Screeps server (non-LAN)" `
  -Direction Inbound -Protocol TCP -LocalPort 21025 `
  -RemoteAddress "0.0.0.0/0" -Action Block -Profile Any

# Allow Screeps server from LAN only (adjust subnet to match your network)
New-NetFirewallRule -DisplayName "Allow Screeps server (LAN)" `
  -Direction Inbound -Protocol TCP -LocalPort 21025 `
  -RemoteAddress "192.168.0.0/16" -Action Allow -Profile Any

# Block Grafana from outside LAN
New-NetFirewallRule -DisplayName "Block Grafana (non-LAN)" `
  -Direction Inbound -Protocol TCP -LocalPort 3000 `
  -RemoteAddress "0.0.0.0/0" -Action Block -Profile Any

# Allow Grafana from LAN only
New-NetFirewallRule -DisplayName "Allow Grafana (LAN)" `
  -Direction Inbound -Protocol TCP -LocalPort 3000 `
  -RemoteAddress "192.168.0.0/16" -Action Allow -Profile Any

# Block InfluxDB from outside LAN
New-NetFirewallRule -DisplayName "Block InfluxDB (non-LAN)" `
  -Direction Inbound -Protocol TCP -LocalPort 8086 `
  -RemoteAddress "0.0.0.0/0" -Action Block -Profile Any
```

> **Adjust `192.168.0.0/16`** to match your actual subnet if it differs (e.g. `10.0.0.0/8`).

### Verify

From a machine on your LAN:
```
# Should succeed
curl http://192.168.1.100:21025/api/version

# From outside your LAN (e.g. mobile hotspot) — should time out or be refused
curl http://<your-public-ip>:21025/api/version
```

### Router: Do Not Forward These Ports

Log in to your router's admin panel and confirm that ports **21025**, **21026**, **3000**, and **8086**
are **not** forwarded to your server machine. Most home routers do not forward ports unless explicitly
configured to do so.

### Optional: Remote Access via Tailscale (VPN)

If you ever need to reach the server from outside your home network, use Tailscale instead of
port forwarding. Tailscale creates a secure peer-to-peer VPN mesh — the server is only reachable
by devices you explicitly authorize.

- Download: https://tailscale.com
- Install on both the server machine and the remote machine
- Connect using the Tailscale IP instead of the LAN IP

---

## 10. Portability: Moving to a New Machine

The entire server state lives in Docker named volumes. Moving requires exporting those volumes and
re-importing them on the destination machine.

### Export from the current machine

```bash
# Stop the stack first (optional but recommended for consistency)
docker compose stop

# Export each volume to a tar archive
docker run --rm -v screeps-server_screeps-data:/data -v "$(pwd)":/backup \
  alpine tar czf /backup/screeps-data.tar.gz -C /data .

docker run --rm -v screeps-server_influxdb-data:/data -v "$(pwd)":/backup \
  alpine tar czf /backup/influxdb-data.tar.gz -C /data .

docker run --rm -v screeps-server_grafana-data:/data -v "$(pwd)":/backup \
  alpine tar czf /backup/grafana-data.tar.gz -C /data .
```

> Volume names are prefixed by the Compose project name (directory name by default).
> If your directory is `sah.screeps.server`, volumes are named `sah.screeps.server_screeps-data`, etc.
> Run `docker volume ls` to confirm exact names.

### Transfer to the new machine

Copy the entire `sah.screeps.server/` directory (including the `.tar.gz` backup files) and your
`.env` + `config/config.yml` files to the new machine.

### Import on the new machine

```bash
# Install Docker Desktop on the new machine first

# Create the volumes by starting and stopping the stack once
docker compose up --no-start
docker compose stop

# Import data into each volume
docker run --rm -v screeps-server_screeps-data:/data -v "$(pwd)":/backup \
  alpine sh -c "cd /data && tar xzf /backup/screeps-data.tar.gz"

docker run --rm -v screeps-server_influxdb-data:/data -v "$(pwd)":/backup \
  alpine sh -c "cd /data && tar xzf /backup/influxdb-data.tar.gz"

docker run --rm -v screeps-server_grafana-data:/data -v "$(pwd)":/backup \
  alpine sh -c "cd /data && tar xzf /backup/grafana-data.tar.gz"

# Update LAN_IP in .env to the new machine's LAN IP
# Then start the stack
docker compose up -d
```

---

## 11. Backup and Restore

Regular backups protect against data loss from machine failure or accidental resets.

### Quick Backup Script

```bash
#!/usr/bin/env bash
# Run from the sah.screeps.server directory
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="./backups/$TIMESTAMP"
mkdir -p "$BACKUP_DIR"

for VOLUME in screeps-data influxdb-data grafana-data; do
  # Adjust project prefix if needed (run `docker volume ls` to verify)
  FULL_NAME="sah.screeps.server_${VOLUME}"
  docker run --rm \
    -v "${FULL_NAME}:/data" \
    -v "$(pwd)/${BACKUP_DIR}:/backup" \
    alpine tar czf "/backup/${VOLUME}.tar.gz" -C /data .
  echo "Backed up $FULL_NAME → $BACKUP_DIR/$VOLUME.tar.gz"
done

echo "Backup complete: $BACKUP_DIR"
```

### Restore a Specific Volume

```bash
VOLUME=screeps-data
BACKUP_FILE=./backups/20260101_120000/screeps-data.tar.gz

docker compose stop screeps-server   # stop the relevant service first

docker run --rm \
  -v "sah.screeps.server_${VOLUME}:/data" \
  -v "$(pwd):/backup" \
  alpine sh -c "rm -rf /data/* && cd /data && tar xzf /backup/${BACKUP_FILE}"

docker compose start screeps-server
```

---

## 12. Stopping and Removing the Stack

```bash
# Stop all services (preserves volumes)
docker compose stop

# Stop and remove containers (preserves volumes)
docker compose down

# Stop, remove containers AND volumes (destructive — data is lost)
docker compose down -v
```

---

## 13. References

| Resource | URL |
|---|---|
| screepers/screeps-launcher | https://github.com/screepers/screeps-launcher |
| Docker Hub: screeps-launcher | https://hub.docker.com/r/screepers/screeps-launcher |
| Docker Desktop for Windows | https://www.docker.com/products/docker-desktop/ |
| Screeps official server npm | https://github.com/screeps/screeps |
| Screeps private server guide (Ubuntu) | https://docs.screeps.com/contributed/ps_ubuntu.html |
| Steam API key (free) | https://steamcommunity.com/dev/apikey |
| Tailscale (VPN for remote access) | https://tailscale.com |
| Docker volume backup patterns | https://docs.docker.com/storage/volumes/#backup-restore-or-migrate-data-volumes |
