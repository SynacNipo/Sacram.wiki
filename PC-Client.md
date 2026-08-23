# PC Client Setup

The easy way to get systemwide internet (TCP **and** UDP) through the phone — no
virtual network card / TUN driver needed.

**Recommended: Proxifier** — a SOCKS5 client for Windows that routes every
program's traffic (TCP + UDP, including DNS) through the phone's SOCKS5 proxy.
Unlike a TUN-based client it doesn't need admin or a kernel driver, and UDP
works out of the box.

> ⚠️ **UDP is for advanced users.** It's validated end-to-end, but only enable
> the **UDP** option in Proxifier if you know what you're doing (e.g. games,
> voice, DNS-over-UDP). Plain browsing only needs TCP.

## Option 1 — Proxifier (recommended, simple)

### Step 1: Download
[proxifier.com](https://www.proxifier.com/) — install the standard build
(free 31-day trial; any SOCKS5-capable client works the same).

### Step 2: Add the phone as a SOCKS5 proxy
1. Open Proxifier → **Profile → Proxy Servers → Add**.
2. Set:
   - **Address:** `192.168.49.1`
   - **Port:** `1080`
   - **Protocol:** `SOCKS5`
   - Tick **UDP** (enables UDP ASSOCIATE so games/voice/DNS work)
3. Click **OK**, then **Check** to confirm it connects, then **OK** again.

### Step 3: Route all traffic through it
1. **Profile → Proxification Rules** → select the default `Direct` rule and set
   its **Action** to the `192.168.49.1:1080` proxy (or just set the proxy server
   as the default for all apps).
2. Make sure the rule covers `Any` application and `All` target hosts.
3. Connect your PC to the phone's WiFi Direct hotspot first, then start
   Proxifier — every program (browser, games, Discord, etc.) now goes through
   the phone with both TCP and UDP.

> Tip: add the phone subnet (`192.168.49.0/24`) as a **Direct** rule so you can
> still reach the control panel at `http://192.168.49.1:8283/` without looping.

## Option 2 — Manual Windows proxy (TCP only, no UDP)

Windows Settings → Network & internet → Proxy → Manual proxy:
- Address `192.168.49.1`, Port `8282`, HTTP
- ⚠️ TCP only: browsers yes, games / Discord voice / UDP apps **no**
- Full guide with screenshots: [Windows-Connect](https://github.com/SynacNipo/Sacram/wiki/Windows-Connect)

## Why a SOCKS5 client (not a plain system proxy)?

Plain "system proxy" only catches apps that consciously use it. A SOCKS5 client
like Proxifier intercepts all traffic of every program (TCP, UDP, DNS) and
forwards it through the phone's SOCKS5 server on port `1080` — so UDP works
without any TUN driver.
