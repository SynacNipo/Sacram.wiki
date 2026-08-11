Sacram UDP Bridge turns a spare Android phone into a systemwide TCP+UDP proxy over a WiFi Direct hotspot.

- **Phone side**: WiFi Direct AP (own SSID/password) + proxy — SOCKS5 (TCP + UDP, port 1080) or plain HTTP (TCP only, port 8282) — switch in-app via the second tab
- **PC side**: join the hotspot, run a TUN-mode client (mihomo / Clash Verge Rev) pointed at `192.168.49.1:1080` (SOCKS5) or `http://192.168.49.1:8282` (HTTP)

Get the APK: GitHub → **Actions** tab → latest build → download `sacram.apk`.

## How it works (1-2-3)

1. **Phone**: install, grant permissions, set a WiFi password (8-63 chars), tap **START PROXY**. The phone creates a hotspot like `DIRECT-SASacramAP` and runs the proxy on it (SOCKS5 on the Proxy tab, HTTP on the HTTP tab).
2. **PC**: connect to that hotspot with the shown password.
3. **PC**: run a TUN-mode client so EVERY program goes through the phone — TCP, UDP, DNS. A normal system proxy is NOT enough: most apps (games, UDP apps) ignore it. TUN creates a virtual network card that captures everything.

## TUN clients (PC)

### mihomo (CLI, recommended - lightweight)
```
mihomo-windows-amd64-v3.exe -f config.yaml
```
`config.yaml`:
```yaml
mixed-port: 7890
tun:
  enable: true
  stack: mixed
dns:
  enable: true
  nameserver: [1.1.1.1]
proxies:
  - name: phone
    type: socks5
    server: 192.168.49.1
    port: 1080
    udp: true
proxy-groups:
  - name: auto
    type: select
    proxies: [phone]
rules:
  - MATCH,auto
```
Run PowerShell **as Administrator** (TUN needs it).

### Clash Verge Rev (GUI)
1. Download from github.com/clash-verge-rev/clash-verge-rev/releases
2. Profiles → + New → paste the proxy/group/rules from above (server `192.168.49.1`, port `1080`, `udp: true`)
3. Settings → **TUN Mode ON** (accept admin once)

## Config file (phone)

Auto-created at `Android/data/com.sacram.proxy/files/Sacram/config.txt`

```
ssid=SacramAP
password=yourpass
port=1080
proxy_mode=socks5|http
http_port=8282
telemetry_prompted=true
telemetry_enabled=true
collector_url=https://sacram-telemetry.synacnipo.workers.dev
```

Editing the file while the proxy runs auto-restarts the proxy.

## Keep-alive (aggressive battery savers)

- Settings → Apps → Sacram → **Battery optimization: Not optimized**
- **Autostart**: Settings → Apps → Sacram → Autostart → enable
- Lock the app in the recent-apps list (padlock icon) so it isn't swiped away
- Disable aggressive "Smart/Adaptive battery" modes if present; exact menu names vary by phone brand — the app's Keep-Alive tab has shortcuts

## Telemetry

Opt-in, anonymous. Sent only if you agree: device model, Android version, app version, proxy success/errors, and a 30-minute heartbeat while the app is open. Never SSID, password, IPs or personal data. Disable anytime via `telemetry_enabled=false` in config.txt.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Pages fail on PC | Phone must show "clients connected: 1"; proxy running |
| No internet while mihomo runs | Phone proxy died → stop mihomo to recover |
| UDP trouble | `stack: mixed` → `stack: system` in mihomo config.yaml |
| Phone says "could not auto-enable WiFi" | Normal on Android 13+ (blocked API) - the app tries anyway |
| "Device has no WiFi Direct support" | That phone/hardware can't make P2P groups |
| Hotspot SSID changed | Phone prepends `DIRECT-xx` - that's Android's rule |

## FAQ

**Why WiFi Direct instead of a normal hotspot?** A normal Android hotspot
(tethering) is easily detected by carriers as hotspot usage — so it gets
throttled or counts against hotspot data limits. WiFi Direct creates a peer
network that isn't reported the same way, so the carrier can't throttle or
count it as tethering — even if you're not on an unlimited data plan.

**Why TUN on the PC?** System proxy = only apps that consciously use it (browsers). Games, UDP apps and many programs ignore it entirely. TUN catches everything.

**Ports?** SOCKS5 TCP and UDP on `192.168.49.1:1080` (configurable), HTTP on `192.168.49.1:8282`.
`192.168.49.1` is the phone's WiFi Direct gateway.

## Pages

- [Noob-Guide](https://github.com/SynacNipo/Sacram/wiki/Noob-Guide) — every term explained like you're 5 (real-world examples)
- [PC-Client](https://github.com/SynacNipo/Sacram/wiki/PC-Client) — mihomo / TUN, systemwide TCP+UDP
- [Windows-Connect](https://github.com/SynacNipo/Sacram/wiki/Windows-Connect) — simple built-in HTTP proxy method (TCP only, no UDP)
- [Keep-Alive](https://github.com/SynacNipo/Sacram/wiki/Keep-Alive) — battery savers / autostart