# uptime-kuma

[Uptime Kuma](https://github.com/louislam/uptime-kuma) monitoring stack — Docker Compose,
deployed as a Dockhand git stack on the homelab Docker host.

- Web UI: `http://<host>:3001`
- Image: `louislam/uptime-kuma:2`
- Data: named volume `kuma_data` → `/app/data` (kuma.db, screenshots, uploads)

## Deploy

```bash
docker compose up -d
```

Or via Dockhand: add this repo as a git stack (no env vars required).