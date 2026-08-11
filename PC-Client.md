# PC Client Setup

The easy way to get systemwide internet (TCP **and** UDP) through the phone.

**Recommended: Mihomo CLI — 3 steps, no GUI to configure.**
(Clash Verge Rev is an optional alternative at the bottom.)

## Option 1 — Mihomo CLI (recommended, simple)

### Step 1: Download
[github.com/MetaCubeX/mihomo/releases](https://github.com/MetaCubeX/mihomo/releases)
→ download `mihomo-windows-amd64-v3.exe` and put it in a folder, e.g. `C:\mihomo\`.

### Step 2: Create config.yaml
In the SAME folder, create a file named `config.yaml` with this exact content:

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

### Step 3: One-click launcher (recommended)
Create a `SacramConnect.bat` file in the same folder:

```bat
@echo off
net session >nul 2>&1
if %errorlevel% neq 0 (
    powershell -Command "Start-Process -FilePath '%~f0' -Verb runAs"
    exit /b
)
cd /d "%~dp0"
mihomo-windows-amd64-v3.exe -f config.yaml
pause
```

Now just **double-click `SacramConnect.bat`** whenever you want to connect:
it asks for admin once, starts mihomo, and shows live `[TCP]`/`[UDP]` traffic.
Close the window to stop.

> Without the .bat: open a terminal **as Administrator** in the folder and run
> `.\mihomo-windows-amd64-v3.exe -f config.yaml` (TUN needs admin).

## Option 2 — Manual Windows proxy (TCP only, no UDP)

Windows Settings → Network & internet → Proxy → Manual proxy:
- Address `192.168.49.1`, Port `8282`, HTTP
- ⚠️ TCP only: browsers yes, games / Discord voice / UDP apps **no**
- Full guide with screenshots: [Windows-Connect](https://github.com/SynacNipo/Sacram/wiki/Windows-Connect)

## Option 3 — Clash Verge Rev (GUI, optional)

1. Download: [github.com/clash-verge-rev/clash-verge-rev/releases](https://github.com/clash-verge-rev/clash-verge-rev/releases)
2. Profiles → **+ New** → paste:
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

## Why TUN?

Plain "system proxy" only catches apps that consciously use it. TUN installs a
virtual network card; the OS sends ALL traffic of every program (TCP, UDP, DNS)
into it, and the client forwards it through the phone. TUN = systemwide, and the
only way UDP works. Mihomo enables TUN automatically with the config above.