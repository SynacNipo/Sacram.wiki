# Telemetry dashboard

The telemetry collector (`collector_url`, default `https://sacram-telemetry.synacnipo.workers.dev`) ships a small web dashboard showing live and historical events from your phone(s): tunnels, CONNECT requests, heartbeats, and P2P group drops.

![Telemetry dashboard](UpdatedTelemetry.png)

*The dashboard: an event table of proxy health events. No browsing history is stored.*

## What the rows mean

- `http_tunnel` / `http_request` — each proxied connection: port, bytes up/down, latency (`dms`) and first-byte time.
- `heartbeat` — uptime, client count, mode, battery and charging state.
- `p2p_group_recreated` — why the WiFi Direct group was rebuilt (e.g. `inactivity_drop`).
- `proxy_started` / `proxy_stopped` — mode and ports when the proxy (re)starts.

## Privacy

Destination hosts (the sites you visit) are **never collected or stored** — only connection health (ports, bytes, latency, status codes). There is no browsing history in the telemetry, so it can't leak the domains you visited.
