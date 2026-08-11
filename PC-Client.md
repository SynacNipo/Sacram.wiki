# PC Client Setup

Three options. All need the phone's SOCKS5 address, shown in the app when RUNNING
(default `192.168.49.1:1080`).

## Option 1 — Mihomo CLI (lightweight, recommended)

Download: github.com/MetaCubeX/mihomo/releases → `mihomo-windows-amd64-v3.exe`

`config.yaml` (same folder):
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

Run as Administrator (TUN needs admin):
```
.\mihomo-windows-amd64-v3.exe -f config.yaml
```
You'll see `[TCP]`/`[UDP]` lines in the logs = traffic flowing through the phone.

## Option 2 — Clash Verge Rev (GUI)

1. Download: github.com/clash-verge-rev/clash-verge-rev/releases
2. Profiles → **+ New** → paste this (port 1080, udp: true):
```yaml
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
3. Select the profile → Settings → **TUN Mode ON** (accept admin once)

## Option 3 — Manual system proxy (TCP only, not recommended)

Windows Settings → Network → Proxy → manual:
- Address `192.168.49.1`, Port `1080`, type SOCKS5
- ⚠️ Works only for browsers; games/UDP/DNS won't go through the phone

## Why TUN?

Plain "system proxy" only catches apps that consciously use it. TUN installs a
virtual network card; the OS sends ALL traffic of every program (TCP, UDP, DNS)
into it, and the client forwards it through the phone. TUN = systemwide, and the
only way UDP works.