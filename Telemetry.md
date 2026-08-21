# Telemetry dashboard

The telemetry collector (`collector_url`, default `https://sacram-telemetry.synacnipo.workers.dev`) ships a small web dashboard showing live and historical events from your phone(s): tunnels, CONNECT requests, heartbeats, and P2P group drops.

![Telemetry dashboard](TelemetryLooksLike.png)

*The dashboard: an event table. Hosts are blacked out and revealed only on hover.*

## What the rows mean

- `http_tunnel` / `http_request` — each proxied connection: host, port, bytes up/down, latency (`dms`) and first-byte time.
- `heartbeat` — uptime, client count, mode, battery and charging state.
- `p2p_group_recreated` — why the WiFi Direct group was rebuilt (e.g. `inactivity_drop`).
- `proxy_started` / `proxy_stopped` — mode and ports when the proxy (re)starts.

## Privacy

Hosts in the views are redacted by default (black until you hover) so the page doesn't leak the domains you visited to shoulder-surfers or screenshots.
