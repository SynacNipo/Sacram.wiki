# Telemetry dashboard

The telemetry collector (`collector_url`, default `https://sacram-telemetry.synacnipo.workers.dev`) ships a small web dashboard showing live and historical events from your phone(s): tunnels, CONNECT requests, heartbeats, and P2P group drops.

![Telemetry dashboard](TelemetryLooksLike.png)

*The dashboard: a token login gate, then an event table. Hosts are blacked out and revealed only on hover.*

## Viewing it

The dashboard is protected by the `VIEW_TOKEN` (same value as `collector_token` in your config). Two ways in:

- **Login page** — open the root URL and type the token in the password field. On success it drops a session cookie, so you stay logged in (~24h) and can just browse normally afterwards.
- **Token in URL / header** — append `?token=YOUR_TOKEN` or send `Authorization: Bearer YOUR_TOKEN`. These also set the cookie for future visits.

Raw JSONL is at `/data?raw` (hosts shown plainly there). In the HTML views the host column is blacked out and revealed on hover for privacy.

## What the rows mean

- `http_tunnel` / `http_request` — each proxied connection: host, port, bytes up/down, latency (`dms`) and first-byte time.
- `heartbeat` — uptime, client count, mode, battery and charging state.
- `p2p_group_recreated` — why the WiFi Direct group was rebuilt (e.g. `inactivity_drop`).
- `proxy_started` / `proxy_stopped` — mode and ports when the proxy (re)starts.

## Privacy

Hosts in the HTML views are redacted by default (black until you hover) so the page doesn't leak the domains you visited to shoulder-surfers or screenshots. Only the `VIEW_TOKEN` holder can un-redact them.
