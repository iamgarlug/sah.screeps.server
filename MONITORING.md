# MONITORING.md — Server Monitoring & Data Extraction

How to connect to the private Screeps server, authenticate, query the API, and extract telemetry.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Authentication](#2-authentication)
3. [Key API Endpoints](#3-key-api-endpoints)
4. [Using node-screeps-api](#4-using-node-screeps-api)
5. [WebSocket Subscriptions (Real-Time)](#5-websocket-subscriptions-real-time)
6. [screeps-grafana: How the Stats Bridge Works](#6-screeps-grafana-how-the-stats-bridge-works)
7. [What to Write in Memory.stats (Bot Side)](#7-what-to-write-in-memorystats-bot-side)
8. [References](#8-references)

---

## 1. Architecture Overview

```
Screeps Game Engine (tick loop)
  │
  ├── Writes metrics to Memory.stats each tick
  │
  ↓
Screeps Server HTTP API
  │
  ├── screeps-grafana bridge (polls /api/user/memory)
  │     └── Writes to InfluxDB
  │
  └── Direct API queries (curl, node-screeps-api, custom scripts)
        └── Ad-hoc inspection, CI checks, external dashboards
```

Data flow for the Grafana dashboard:

```
Memory.stats (in-game) → API polling → screeps-grafana → InfluxDB → Grafana panels
```

Persisted in InfluxDB — survives server restarts and machine migrations.

---

## 2. Authentication

### Private Server vs. Public Server

On your private server, authentication works differently from screeps.com:

| Feature | screeps.com | Private server |
|---|---|---|
| Login method | Steam OAuth | Username + password (local accounts) |
| Token endpoint | `/api/auth/steam` | `/api/auth/signin` |
| Token format | Bearer token in `X-Token` header | Same |
| Token expiry | No expiry | No expiry |

### Obtaining a Token via HTTP

```bash
# Replace with your Steam username, per-account password (SETUP.md §6 Step 2), and LAN IP
curl -X POST http://192.168.1.100:21025/api/auth/signin \
  -H "Content-Type: application/json" \
  -d '{"email":"YourSteamUsername","password":"YourChosenPassword"}'
```

Response:
```json
{ "ok": 1, "token": "abc123yourtokenhere" }
```

Save this token — use it in all subsequent requests via the `X-Token` header.

> **Security:** `YourChosenPassword` is the screepsmod-auth password set in SETUP.md §6 Step 2.
> It must be **different from your Steam account password**.

### Using a Token

```bash
# All API calls require this header:
curl -H "X-Token: abc123yourtokenhere" \
  http://192.168.1.100:21025/api/version
```

### screepsmod-auth Token Management

If `screepsmod-auth` is installed (recommended — it's in `config.yml.sample`), you can generate
persistent API tokens through the server admin interface. These are preferable to session tokens for
automation.

> **Reference:** https://github.com/ScreepsMods/screepsmod-auth

---

## 3. Key API Endpoints

All endpoints are relative to your server base URL: `http://<LAN_IP>:21025`

The Screeps server exposes a REST API identical to the public screeps.com API. Below are the most
useful endpoints for monitoring and data extraction.

> **Full endpoint reference:** https://github.com/screepers/node-screeps-api/blob/master/docs/Endpoints.md

### Server Info

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/version` | Server version, protocol info. No auth required. |

```bash
curl http://192.168.1.100:21025/api/version
```

### User / Memory

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/auth/me` | Authenticated user info, GCL, CPU limit |
| `GET` | `/api/user/memory` | Full `Memory` object (very large) |
| `GET` | `/api/user/memory?path=stats` | Only `Memory.stats` (preferred — much smaller) |
| `POST` | `/api/user/memory` | Write to Memory (for admin commands) |
| `GET` | `/api/user/code` | Current bot code (all branches) |
| `POST` | `/api/user/code` | Deploy new code |

```bash
# Read only Memory.stats
curl -H "X-Token: your_token" \
  "http://192.168.1.100:21025/api/user/memory?path=stats"
```

### Game State

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/game/room-overview?interval=8&room=W5N5` | Room energy, controller, power over time |
| `GET` | `/api/game/room-terrain?room=W5N5` | Room terrain bitmap |
| `GET` | `/api/game/room-objects?room=W5N5` | All game objects in a room |
| `GET` | `/api/game/time` | Current game tick |

```bash
# Get current tick number
curl -H "X-Token: your_token" \
  http://192.168.1.100:21025/api/game/time

# Get room overview for the last 8 ticks
curl -H "X-Token: your_token" \
  "http://192.168.1.100:21025/api/game/room-overview?interval=8&room=W5N5"
```

### Console

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/user/console` | Send a console command |
| WebSocket | See §5 | Stream console output in real time |

```bash
# Execute a console command
curl -X POST -H "X-Token: your_token" \
  -H "Content-Type: application/json" \
  -d '{"expression":"Game.time"}' \
  http://192.168.1.100:21025/api/user/console
```

---

## 4. Using node-screeps-api

The `node-screeps-api` library is a JavaScript/TypeScript wrapper around all Screeps API endpoints.
It handles authentication, rate limits, and WebSocket subscriptions.

> **Repository:** https://github.com/screepers/node-screeps-api

### Installation

```bash
npm install screeps-api
```

### Connecting to the Private Server

```typescript
import { ScreepsAPI } from 'screeps-api';

const api = new ScreepsAPI({
  token: 'your_token_here',
  protocol: 'http',
  hostname: '192.168.1.100',
  port: 21025,
  path: '/'
});

// Or authenticate with username/password:
await api.auth('YourSteamUsername', 'YourChosenPassword');
```

### Example: Read Memory.stats

```typescript
const { data } = await api.memory.get('stats');
console.log(JSON.stringify(data, null, 2));
```

### Example: Poll Memory.stats Every Tick

```typescript
import { ScreepsAPI } from 'screeps-api';

const api = new ScreepsAPI({ /* ... */ });
await api.auth('YourSteamUsername', 'YourChosenPassword');

// Get current tick
let lastTick = (await api.game.time()).time;

setInterval(async () => {
  const time = (await api.game.time()).time;
  if (time > lastTick) {
    lastTick = time;
    const { data } = await api.memory.get('stats');
    console.log(`Tick ${time}:`, data);
  }
}, 1000); // poll every second
```

---

## 5. WebSocket Subscriptions (Real-Time)

The server pushes real-time data over a WebSocket connection. This is how the game client receives
live room updates and console output.

### Channels Available

| Channel | Data |
|---|---|
| `user:<id>/cpu` | CPU used, limit, bucket per tick |
| `user/<id>/console` | Console log output per tick |
| `room/<name>` | Full room object update per tick |
| `user/<id>/memory/<path>` | Memory path changes |

### Example: Stream CPU and Console via node-screeps-api

```typescript
import { ScreepsAPI } from 'screeps-api';

const api = new ScreepsAPI({ /* ... */ });
await api.auth('YourSteamUsername', 'YourChosenPassword');

const me = await api.me();
const userId = me._id;

// Connect WebSocket
await api.socket.connect();

// Subscribe to CPU updates
api.socket.subscribe(`user:${userId}/cpu`, (event) => {
  const { cpu, memory } = event.data;
  console.log(`CPU: ${cpu.used}/${cpu.limit} | bucket: ${cpu.bucket}`);
});

// Subscribe to console output
api.socket.subscribe(`user:${userId}/console`, (event) => {
  const { messages } = event.data;
  messages?.log?.forEach((line: string) => console.log('[console]', line));
  messages?.results?.forEach((line: string) => console.log('[result]', line));
});
```

> **Reference:** https://github.com/screepers/node-screeps-api — WebSocket section of README

---

## 6. screeps-grafana: How the Stats Bridge Works

`screeps-grafana` is a Node.js service that:
1. Authenticates with the Screeps server API
2. Polls `Memory.stats` every tick (or on a time interval)
3. Flattens the nested `Memory.stats` object into InfluxDB line protocol
4. Writes the data points to InfluxDB

**Data flow:**

```
Memory.stats = {
  cpu: { used: 12.4, bucket: 8000 }
}
      ↓ flattened by screeps-grafana
stats.cpu.used   = 12.4   (InfluxDB measurement)
stats.cpu.bucket = 8000
```

The measurement naming convention is: `stats.<dotted.path>` where each key becomes a path segment.

See [DASHBOARD.md](DASHBOARD.md) for setup instructions.

> **Reference:** https://github.com/screepers/screeps-grafana

---

## 7. What to Write in Memory.stats (Bot Side)

Add a `recordStats()` call at the end of your tick loop to capture
a consistent snapshot. Keep it lightweight — this runs every tick.

### Recommended Structure

```typescript
// At the end of your main loop tick function:
function recordStats(): void {
  const stats: Record<string, unknown> = {};

  // CPU
  stats['cpu.used']   = Game.cpu.getUsed();
  stats['cpu.limit']  = Game.cpu.limit;
  stats['cpu.bucket'] = Game.cpu.bucket;

  // Per-room stats
  for (const roomName of Object.keys(Game.rooms)) {
    const room = Game.rooms[roomName];
    if (!room.controller?.my) continue;

    const prefix = `rooms.${roomName}`;
    stats[`${prefix}.energy`]               = room.energyAvailable;
    stats[`${prefix}.energyCapacity`]       = room.energyCapacityAvailable;
    stats[`${prefix}.controller.level`]     = room.controller.level;
    stats[`${prefix}.controller.progress`]  = room.controller.progress;
    stats[`${prefix}.controller.needed`]    = room.controller.progressTotal;
  }

  // Creep counts by role (adjust field name to match your memory layout)
  for (const name of Object.keys(Game.creeps)) {
    const role = Memory.creeps[name]?.role;
    if (!role) continue;
    stats[`creeps.${role}`] = ((stats[`creeps.${role}`] as number) || 0) + 1;
  }

  // A/B testing label — tag all metrics with the current bot version
  // stats['meta.version'] = '1.2.0';

  // Assign — screeps-grafana reads this path
  Memory.stats = stats;
}
```

### Tips

- **Keep it flat or shallow** — deeply nested objects take longer to serialize and transfer.
- **Never include large arrays** — InfluxDB fields are scalars (numbers, strings, booleans).
- **Do not include structure IDs** — these are high-cardinality strings and not useful as metrics.
- **Record at the end of the tick** so `getUsed()` captures total CPU cost.
- **Guard against missing data** — wrap in try/catch so a stat failure doesn't crash the tick.

---

## 8. References

| Resource | URL |
|---|---|
| screepers/node-screeps-api | https://github.com/screepers/node-screeps-api |
| node-screeps-api Endpoints.md | https://github.com/screepers/node-screeps-api/blob/master/docs/Endpoints.md |
| screepers/screeps-grafana | https://github.com/screepers/screeps-grafana |
| screepsmod-auth | https://github.com/ScreepsMods/screepsmod-auth |
| Screeps Auth Tokens documentation | https://docs.screeps.com/auth-tokens.html |
| Screeps API documentation | https://docs.screeps.com/api/ |
| screepers/python-screeps (Python API wrapper) | https://github.com/screepers/python-screeps |
| screepers/screeps-world-openapi (OpenAPI spec) | https://github.com/screepers/screeps-world-openapi |
