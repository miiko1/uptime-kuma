# uptime-kuma

[Uptime Kuma](https://github.com/louislam/uptime-kuma) — service uptime monitoring, web UI on
**port 3001** (public at **uptime.miikonet.net** via Caddy → `192.168.1.50:3001`). Deployed as a
Dockhand git stack on the Docker host (192.168.1.50).

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `uptime-kuma` | `louislam/uptime-kuma:2` | single container, no env vars |

## Ports

- `3001:3001` — web UI

## Volumes

| Volume | Mount | Notes |
| --- | --- | --- |
| `kuma_data` (named) | `/app/data` | `kuma.db` (monitors, users, history), screenshots, uploads |

Migrated 2026-12-20 from a bind mount (`./data` in the stack dir) to this named volume; `kuma.db`
carried over intact. The old data dir was left in the stack dir as a backup, and a full backup sits
at `192.168.1.50:/home/<user>/backups/uptime-kuma-migration-20261220`.

## Deploy

```bash
docker compose up -d
```

Or via Dockhand: git stack, no env vars required.

## Operations & gotchas

- **Backups**: the entire state is `kuma_data` — snapshot the volume (or `kuma.db` alone) before
  upgrades; everything else is reproducible.
- **Port collision**: `192.168.1.50:3001` was formerly Dawarich; the stale
  `dawarich.miikonet.net` Caddy block still points here. Kuma owns the port now.
- **Upgrades**: bump the image tag, `docker compose pull && docker compose up -d`. Kuma migrates
  its SQLite DB on boot — keep the volume backup.
- **Monitors**: homelab checks (Caddy, Gitea, NAS, Proxmox, etc.) are configured in the UI, not in
  this repo — the repo only carries the deployment.