# uptime-kuma

[Uptime Kuma](https://github.com/louislam/uptime-kuma) — service uptime monitoring: HTTP/TCP/ping
monitors with a live dashboard, incident history, and alerting (email, webhooks, Telegram, …).
Web UI on **port 3001** (public at **uptime.miikonet.net** via Caddy → `192.168.1.50:3001`).
Deployed as a Dockhand git stack on the Docker host (192.168.1.50).

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `uptime-kuma` | `louislam/uptime-kuma:2` | single container, no env vars |

## Architecture

```
Caddy (uptime.miikonet.net) ──> 192.168.1.50:3001 ──> uptime-kuma:3001
                                                       └── /app/data (named volume kuma_data: kuma.db)
```

One Node.js container; everything (monitors, users, history, screenshots) is a single SQLite
database in `kuma_data`.

### Ports

- `3001:3001` — web UI

### Volumes

| Volume | Mount | Notes |
| --- | --- | --- |
| `kuma_data` (named) | `/app/data` | `kuma.db` (monitors, users, history), screenshots, uploads |

Migrated 2026-12-20 from a bind mount (`./data` in the stack dir) to this named volume; `kuma.db`
carried over intact. The old data dir was left in the stack dir as a backup, and a full backup sits
at `192.168.1.50:/home/<user>/backups/uptime-kuma-migration-20261220`.

## Prerequisites

- Docker Engine + Compose v2. No env vars, no external dependencies.
- ~256 MB RAM; disk grows slowly with monitor history.
- Optional: reverse proxy + DNS (`uptime.<your-domain>`).

## Setup from scratch

### 1. Directory layout

```
uptime-kuma/
└── compose.yaml   # the whole stack
```

### 2. compose.yaml

```yaml
name: uptime-kuma

services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    restart: unless-stopped
    volumes:
      - kuma_data:/app/data
    ports:
      # <Host Port>:<Container Port>
      - "3001:3001"

volumes:
  kuma_data:
```

### 3. Start

```bash
docker compose config
docker compose up -d
```

## Usage

- **Web UI**: `https://uptime.miikonet.net` — the first run is a setup wizard: create the admin
  account, then add monitors (HTTP 200/latency, TCP port, ping, keyword, …) with alert channels.
- **API — socket.io (how the UI actually works)**: Kuma has no official public REST API for
  monitors; the UI drives an internal socket.io API at `/socket.io`. Verified client recipe:
  - Use the **WEBSOCKET transport** — the polling transport drops the session (use
    `io(url, {transport: ["websocket"]})` or `socket.io-client` defaults).
  - `login(username, password, callback)` — pass an ack callback; without it the call no-ops.
  - `getMonitorList(callback)` — takes ONLY the callback (no filter object); the list arrives as
    a **`monitorList` event**, a dict keyed by monitor id (not as the call's return value).
  - **Kuma 2 quirk**: socket `add` is broken (missing `children_i_ds` column → silent failure).
    Insert monitors directly in the container's SQLite, then restart:
    ```bash
    docker exec uptime-kuma-uptime-kuma-1 sqlite3 /app/data/kuma.db \
      "INSERT INTO monitor (...) SELECT <clone-from-existing> FROM monitor WHERE id=1;"
    docker restart uptime-kuma-uptime-kuma-1
    ```
  - Monitor `type` is the **string** `'http'` (not the numeric `1`).
  Monitors across the estate reference this instance (Caddy, Gitea, NAS, Proxmox, …).
- **API — documented surfaces**:
  - **Prometheus metrics**: `GET /metrics` (verified: 401 until you enable it — Settings →
    Prometheus Metrics, then send `Authorization: Bearer <token>`).
  - **Public status pages**: create one under Status Pages; it renders at
    `/status/<slug>` with no auth.
- **Day-2 ops**:

```bash
docker compose stop && docker compose start
docker compose pull && docker compose up -d   # upgrade (SQLite migrates on boot)
docker compose logs -f uptime-kuma
```

## Healthchecks & troubleshooting

- The committed compose has **no healthcheck** — Kuma ships no HTTP health endpoint; a TCP probe
  on 3001 (`test: ["CMD-SHELL", "nc -z 127.0.0.1 3001"]` or node's net module) is the pragmatic
  choice if you fork this stack.
- **UI unreachable but container up**: check the Caddy route (`uptime.miikonet.net` →
  `192.168.1.50:3001`); Kuma serves plain HTTP.
- **Monitors flapping**: Kuma alerts on consecutive failures — tune retry count per monitor
  before wiring alerts.
- **DB locked/corrupt after hard kill**: SQLite in `kuma_data`; restore from the volume backup.

## Operations & gotchas

- **Backups**: the entire state is `kuma_data` — snapshot the volume (or `kuma.db` alone) before
  upgrades; everything else is reproducible:

```bash
docker run --rm -v uptime-kuma_kuma_data:/data -v $PWD:/backup alpine tar czf /backup/kuma-data.tgz -C /data .
```

- **Port collision**: `192.168.1.50:3001` was formerly Dawarich; the stale
  `dawarich.miikonet.net` Caddy block still points here. Kuma owns the port now.
- **Upgrades**: bump the image tag, `docker compose pull && docker compose up -d`. Kuma migrates
  its SQLite DB on boot — keep the volume backup.
- **Monitors**: homelab checks (Caddy, Gitea, NAS, Proxmox, etc.) are configured in the UI, not in
  this repo — the repo only carries the deployment.
- **Deploy here**: Dockhand git stack, no env vars required.