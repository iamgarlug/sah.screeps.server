# DASHBOARD.md — Grafana Dashboard Setup

How to set up the Grafana dashboard, connect it to the Screeps server via screeps-grafana,
add custom metrics, configure A/B testing, and set up alerting.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Setting Up screeps-grafana (Stats Bridge)](#2-setting-up-screeps-grafana-stats-bridge)
3. [Accessing Grafana](#3-accessing-grafana)
4. [Pre-Built Dashboard Panels](#4-pre-built-dashboard-panels)
5. [Adding Custom Metrics](#5-adding-custom-metrics)
6. [A/B Bot Testing Setup](#6-ab-bot-testing-setup)
7. [Alerting](#7-alerting)
8. [Persisting Data Across Server Moves](#8-persisting-data-across-server-moves)
9. [References](#9-references)

---

## 1. Architecture Overview

```
┌────────────────────────────────────────────────────────────────┐
│ Docker Compose Stack                                           │
│                                                                │
│  ┌──────────────┐    poll Memory.stats    ┌──────────────────┐ │
│  │              │ ─────────────────────→  │                  │ │
│  │   screeps-   │                         │  screeps-grafana │ │
│  │   server     │ ←─────────────────────  │  (stats bridge)  │ │
│  │              │   HTTP API responses    │                  │ │
│  └──────────────┘                         └────────┬─────────┘ │
│                                                    │           │
│                                           write    │ InfluxQL  │
│                                           metrics  ↓           │
│  ┌──────────────┐   InfluxQL queries  ┌──────────────────────┐ │
│  │              │ ←────────────────── │                      │ │
│  │   Grafana    │                     │      InfluxDB 1.8    │ │
│  │   (web UI)   │                     │  (time-series store) │ │
│  │              │                     │                      │ │
│  └──────────────┘                     └──────────────────────┘ │
│        ↑                                                       │
│   Browser (any machine on LAN)                                 │
└────────────────────────────────────────────────────────────────┘
```

**Why InfluxDB persists across server changes:**
- InfluxDB lives in its own Docker named volume (`influxdb-data`)
- It is independent of the screeps-server volume
- Moving to a new machine: export the `influxdb-data` volume and import it (see [SETUP.md §10](SETUP.md#10-portability-moving-to-a-new-machine))
- Historical telemetry is never lost due to a server wipe or world reset

---

## 2. Setting Up screeps-grafana (Stats Bridge)

The `screeps-grafana` bridge polls `Memory.stats` from the game server each tick and writes
the metrics to InfluxDB. It must be set up once as a one-time clone step.

> **Repository:** https://github.com/screepers/screeps-grafana

### Step 1 — Clone screeps-grafana into this workspace

```bash
# From the sah.screeps.server directory:
git clone https://github.com/screepers/screeps-grafana.git screeps-grafana
```

This places the screeps-grafana source at `./screeps-grafana/`.

> **Note:** `screeps-grafana/` is gitignored in `.gitignore` — it should not be committed to this
> repository. It is a dependency fetched separately.

### Step 2 — Review screeps-grafana configuration

Inside `./screeps-grafana/`, there will be a configuration file (typically `.screeps.yaml` or
similar — check the screeps-grafana README for the current format).

Configure it to point at your private server:

```yaml
# screeps-grafana config (filename varies by version — check their README)
screeps:
  host: http://screeps-server:21025   # internal Docker service name
  token: your_auth_token_here         # or username/password
```

> **Reference:** https://github.com/screepers/screeps-grafana — check their README for the
> exact configuration file name and format, as it may have changed.

### Step 3 — Uncomment screeps-grafana in docker-compose.yml

Open `docker-compose.yml` and uncomment the `screeps-grafana` service block:

```yaml
  screeps-grafana:
    build: ./screeps-grafana
    container_name: screeps-grafana-bridge
    restart: unless-stopped
    environment:
      - SCREEPS_HOST=${SCREEPS_HOST}
      - SCREEPS_USERNAME=${SCREEPS_USERNAME}
      - SCREEPS_PASSWORD=${SCREEPS_PASSWORD}
      - SCREEPS_TOKEN=${SCREEPS_TOKEN}
      - INFLUXDB_HOST=http://influxdb:8086
      - INFLUXDB_DB=${INFLUXDB_DB}
      - INFLUXDB_USER=${INFLUXDB_USER}
      - INFLUXDB_PASSWORD=${INFLUXDB_USER_PASSWORD}
    networks:
      - screeps-net
    depends_on:
      - screeps-server
      - influxdb
```

### Step 4 — Update .env

Ensure these values are set in your `.env`:

```
SCREEPS_HOST=http://screeps-server:21025
SCREEPS_USERNAME=YourSteamUsername
SCREEPS_PASSWORD=YourChosenPassword
# Or use a token instead:
SCREEPS_TOKEN=your_auth_token
```

> **Security:** `YourChosenPassword` is the screepsmod-auth password set in SETUP.md §6 Step 2.
> It must be **different from your Steam account password**.

### Step 5 — Restart the stack

```bash
docker compose down
docker compose up -d --build
```

### Step 6 — Verify data is flowing

```bash
# Check screeps-grafana logs for errors
docker compose logs -f screeps-grafana

# Query InfluxDB directly to confirm data was written
curl -G "http://192.168.1.100:8086/query" \
  -u "${INFLUXDB_ADMIN_USER}:${INFLUXDB_ADMIN_PASSWORD}" \
  --data-urlencode "db=screeps" \
  --data-urlencode "q=SHOW MEASUREMENTS"
```

You should see measurement names corresponding to your `Memory.stats` keys.

---

## 3. Accessing Grafana

Once the stack is running:

| URL | Description |
|---|---|
| `http://<LAN_IP>:3000` | Grafana web UI (from any machine on your LAN) |
| `http://localhost:3000` | Grafana from the host machine |

### Default Login

```
Username: admin
Password: (value of GRAFANA_ADMIN_USER/GRAFANA_ADMIN_PASSWORD from .env)
```

> **Important:** Change the default password after first login if you haven't already set one in `.env`.
> Grafana → Profile → Change Password.

### Pre-Loaded Resources

When Grafana starts, it automatically provisions:
- **Datasource:** InfluxDB (from `config/grafana-datasource.yml`)
- **Dashboard folder:** "Screeps"
- **Dashboard:** "Screeps Overview" (from `dashboards/screeps-overview.json`)

No manual dashboard import is needed.

---

## 4. Pre-Built Dashboard Panels

The `dashboards/screeps-overview.json` file loads a pre-configured dashboard with the following panels.

> **Note:** Panel queries use placeholder measurement names based on a standard `Memory.stats`
> structure. You may need to adjust them to match your actual bot output.
> See §5 for how to identify your measurement names in InfluxDB.

| Panel | Type | Measurement (default) | Description |
|---|---|---|---|
| **CPU Used (last tick)** | Gauge | `stats.cpu.used` | Current tick CPU with red/yellow/green thresholds at 18/14ms |
| **CPU Bucket** | Gauge | `stats.cpu.bucket` | Bucket level 0–10000; red below 2000, green above 5000 |
| **CPU Over Time** | Time series | `stats.cpu.used`, `stats.cpu.bucket` | Historical CPU trend |
| **Room Energy Available** | Time series | `stats.rooms.energy` | Energy per room, one line per room (tagged) |
| **Controller Progress** | Time series | `stats.rooms.controller.progress` | Controller XP progress per room |
| **Creep Count by Role** | Time series | `stats.creeps` | Creep population by role (tagged) |
| **Getting Started** | Text | — | In-dashboard setup notes |

### Adjusting Panel Queries

1. In Grafana, click the panel title → **Edit**
2. In the query editor, update the measurement name to match what InfluxDB received
3. To see all measurement names: run `SHOW MEASUREMENTS` in InfluxDB (see §2 Step 6)
4. Click **Apply** → **Save dashboard**

---

## 5. Adding Custom Metrics

Any key you add to `Memory.stats` in your bot code automatically flows through screeps-grafana
into InfluxDB and becomes queryable in Grafana.

### Bot Side (TypeScript)

Add metrics to `Memory.stats` at the end of your tick loop. See [MONITORING.md §7](MONITORING.md#7-what-to-write-in-memorystats-bot-side) for the recommended structure.

```typescript
// Example: spawn utilization
for (const spawnName of Object.keys(Game.spawns)) {
  const spawn = Game.spawns[spawnName];
  Memory.stats[`spawns.${spawnName}.busy`] = spawn.spawning ? 1 : 0;
}

// Example: track a custom counter this tick
Memory.stats['combat.deathsThisTick'] = /* your value here */ 0;
```

### Grafana Side

1. Go to the **Screeps Overview** dashboard (or create a new one)
2. Click **Add panel** → **Time series**
3. Set datasource to **InfluxDB**
4. Enable **Raw query** and enter:
   ```
   SELECT mean("value") FROM "stats.spawns.Spawn1.busy"
   WHERE $timeFilter
   GROUP BY time($__interval) fill(null)
   ```
5. Replace the measurement name with your actual metric path

> **Tip:** Use `SHOW MEASUREMENTS` in InfluxDB to discover all available measurement names.

---

## 6. A/B Bot Testing Setup

Track and compare the performance of different bot versions or configurations side-by-side.

### Strategy

Tag every metric with a `version` or `config` label in `Memory.stats`. screeps-grafana will carry
this tag through to InfluxDB, and Grafana can filter or group by it.

### Bot Side

```typescript
// In your tick loop, before writing stats:
const BOT_VERSION = '1.2.0';          // bump this when changing configs
const CONFIG_LABEL = 'aggressive';    // descriptive label for this run's strategy

Memory.stats['meta.version'] = BOT_VERSION;
Memory.stats['meta.config']  = CONFIG_LABEL;
```

### Grafana Side: Compare Two Runs

Create a panel with two queries, one for each version:

```
// Query A — version 1.1.0
SELECT mean("value") FROM "stats.cpu.used"
WHERE "meta.version" = '1.1.0' AND $timeFilter
GROUP BY time($__interval) fill(null)

// Query B — version 1.2.0
SELECT mean("value") FROM "stats.cpu.used"
WHERE "meta.version" = '1.2.0' AND $timeFilter
GROUP BY time($__interval) fill(null)
```

Rename the series aliases to the version labels so the legend is readable.

### Tip: Use Grafana Variables for Dynamic Filtering

1. Go to Dashboard Settings → Variables → Add variable
2. Type: **Query**, Name: `version`
3. Query: `SHOW TAG VALUES FROM "stats.cpu.used" WITH KEY = "meta.version"`
4. In panel queries, use `WHERE "meta.version" = '$version'`
5. Grafana renders a dropdown to switch between versions

---

## 7. Alerting

Grafana supports alerting on metric thresholds. Useful rules for a Screeps server:

### Setup: Notification Channel

1. Grafana → Alerting → Contact points → Add contact point
2. Configure a channel: email, Slack webhook, Discord webhook, etc.
3. Reference: https://grafana.com/docs/grafana/latest/alerting/

### Recommended Alert Rules

| Alert | Condition | Meaning |
|---|---|---|
| **CPU bucket critical** | `stats.cpu.bucket` < 2000 | Bot is throttled; tick loop is being cut short |
| **CPU bucket empty** | `stats.cpu.bucket` < 500 | Bot in SURVIVE mode; only tower defense running |
| **No data (bot crashed)** | No data for 5+ minutes | Bot threw an uncaught error and is not running |
| **Energy starvation** | `stats.rooms.*.energy` < 50 for 10+ ticks | Room is energy-starved; creeps are idle |

### Creating an Alert (Grafana 9+)

1. Open a panel → **Edit** → **Alert** tab
2. Set the query, condition, and threshold
3. Assign the contact point you configured

---

## 8. Persisting Data Across Server Moves

InfluxDB data is stored in the `influxdb-data` Docker named volume and is completely independent of
the Screeps server world data. This means:

- **World reset / `system.resetAllData()`** — game state is wiped, but InfluxDB history is preserved
- **New bot code deployment** — no effect on historical metrics
- **Moving to a new machine** — export the `influxdb-data` volume (see [SETUP.md §10](SETUP.md#10-portability-moving-to-a-new-machine))

### Grafana Dashboard Persistence

Grafana dashboard definitions (`.json` files in `./dashboards/`) are part of this repository.
They are provisioned from disk at startup — no UI export needed to preserve them.

When you customize a dashboard in the Grafana UI, the changes are written back to `grafana-data`.
To persist them in the repository:
1. Dashboard → Share → Export → Download JSON
2. Overwrite the file in `./dashboards/`
3. Commit to git

---

## 9. References

| Resource | URL |
|---|---|
| screepers/screeps-grafana | https://github.com/screepers/screeps-grafana |
| screepers/node-screeps-api | https://github.com/screepers/node-screeps-api |
| InfluxDB 1.8 Query Language (InfluxQL) | https://docs.influxdata.com/influxdb/v1/query_language/ |
| InfluxDB 1.8 SHOW MEASUREMENTS | https://docs.influxdata.com/influxdb/v1/query_language/explore-schema/#show-measurements |
| Grafana provisioning documentation | https://grafana.com/docs/grafana/latest/administration/provisioning/ |
| Grafana alerting documentation | https://grafana.com/docs/grafana/latest/alerting/ |
| Grafana template variables | https://grafana.com/docs/grafana/latest/dashboards/variables/ |
| screepers/screeps-stats (Elasticsearch/Kibana) | https://github.com/screepers/screeps-stats |
