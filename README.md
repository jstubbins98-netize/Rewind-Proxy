# Rewind-Proxy

A web proxy server that lets **old computers from the 1990s and 2000s browse the internet** by routing every request through the [Internet Archive Wayback Machine](https://web.archive.org/).

Old browsers (Netscape Navigator, Internet Explorer 5/6, early Opera, iCab, early Safari) cannot connect to modern websites — they lack TLS 1.2/1.3, their certificate stores are stale, and modern security headers crash them. Rewind-Proxy sits in the middle: it speaks plain HTTP/1.0 to the old browser and handles all modern HTTPS and TLS itself, then serves back a cleaned-up archived page from the era you want.

The intended setup is **any Linux computer** plugged directly into the old computer with an ethernet cable — no router or network switch needed. That Linux host can be a desktop, laptop, mini PC, thin client, home server, single-board computer (such as a Raspberry Pi, Orange Pi, or similar), or a virtual machine with a dedicated ethernet interface or USB-to-Ethernet adapter.

---

## How It Works

```
Old browser ── plain HTTP/1.0 ──► Rewind-Proxy :8080
                                        │
                           1. Find best Wayback snapshot
                           2. Fetch over modern HTTPS/TLS
                           3. Rewrite all links → back through proxy
                           4. Strip Wayback toolbar + modern headers
                                        │
                                        ▼
                            Clean archived HTML served
                            over plain HTTP to old browser
```

For every request the proxy:

1. **Finds the closest snapshot** — queries the Wayback CDX API for archived captures (offering a chooser page when multiple captures exist), then falls back to the availability API or a direct `web.archive.org/web/TIMESTAMP/` URL.
2. **Fetches it over modern HTTPS** — the old computer never touches TLS; the proxy handles it.
3. **Rewrites all links and resources** — every `href`, `src`, `action`, and CSS `url()` in the page is rewritten so the next click also goes through the proxy rather than out to the open internet (where the old browser would fail).
4. **Strips incompatible content** — the Wayback Machine injects its own JavaScript toolbar, CSS banner, and modern security headers. These are all removed before the page is sent to the old browser.
5. **Adds a thin info bar** at the top of every page showing the archive date, a link to browse the site's full history, and a link home.

---

## Features

- Works with any browser that supports HTTP proxy settings — including Netscape 4, IE 5/6, Opera 7/8, Mosaic, Lynx, iCab, and classic Mac OS / Mac OS X browsers
- Two usage modes: **browser proxy settings** (type any URL in the address bar) and **direct home page** (open `http://<host-ip>:8080/` and use the form)
- Date picker on the home page — choose any year from 1996 to the present
- Snapshot chooser page when a URL has multiple archived captures
- Quick links to popular 1990s/2000s sites (Yahoo!, Google, BBC, CNN, Wikipedia, GeoCities, AltaVista, Ask Jeeves)
- **Automatic Linux ethernet wizard** — works on any Linux distribution, selects a safe wired port, protects the host's default-route interface, configures a private static IP, installs/runs `dnsmasq` for DHCP, and shows live connection status
- Strips `Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options`, and other modern headers that break old browsers
- Fixes gzip encoding issues (decompresses before forwarding so old browsers don't see raw compressed data)
- Threaded server — handles multiple requests simultaneously

---

## Requirements

- Python 3.10 or later
- Dependencies from `requirements.txt` (`requests`, `beautifulsoup4`, `lxml`), installed automatically by `./setup.sh`
- Internet connection on the machine running the proxy
- For automatic direct-cable ethernet setup: any Linux distribution, `sudo` access, and a wired ethernet port (built-in or USB-to-Ethernet) that is not carrying the host's default internet route

---

## Quick Start (any machine)

```bash
cd rewind-proxy
chmod +x setup.sh
./setup.sh
./venv/bin/python run.py
```

The proxy starts on `0.0.0.0:8080`. Open `http://<this-machine-ip>:8080/` in any browser to reach the home page, or configure your browser's HTTP proxy settings to point to this machine.

```bash
./venv/bin/python run.py --host 0.0.0.0 --port 8080 --interface enp3s0 --headless --debug
```

| Option | Default | Description |
|--------|---------|-------------|
| `--host` | `0.0.0.0` | Bind address |
| `--port` | `8080` | Port to listen on |
| `--interface NAME` | auto | Wired Linux interface for the old computer, such as `eth0`, `enp3s0`, or `enx...` |
| `--headless` | off | Disable the web UI; serve only a plain-text status at `/` |
| `--debug` | off | Verbose debug logging |

On Linux, Rewind-Proxy automatically selects a wired interface that is not carrying the default internet route. This prevents it from replacing the IP address on the interface the host is using for internet access. If more than one suitable wired port exists, select one explicitly with `--interface`.

Examples:

```bash
# Automatically select a safe wired port
sudo ./venv/bin/python run.py

# Use a specific wired port
sudo ./venv/bin/python run.py --interface enp3s0

# Run any Linux host in headless mode
sudo ./venv/bin/python run.py --interface eth0 --headless
```

The automatic `dnsmasq` and `ip` tool installers support `apt`, `dnf`, `yum`, `zypper`, `pacman`, and `apk`.

---

## Linux Ethernet Setup — Full Guide

Any Linux computer can act as the bridge between the modern internet and an old computer over a single ethernet cable. No Wi-Fi is needed on the old machine.

### Supported Linux Hosts

You can use almost any machine running a modern Linux distribution (Debian, Ubuntu, Linux Mint, Fedora, Arch, openSUSE, Alpine, Raspberry Pi OS, etc.):

- **Laptops & desktops** — use built-in Wi-Fi for internet and the ethernet port for the old computer
- **Mini PCs, thin clients, & home servers** — great for an always-on retro browsing station (especially models with dual ethernet ports)
- **Single-board computers (SBCs)** — Raspberry Pi (any model with ethernet + Wi-Fi or a USB-to-Ethernet adapter), Orange Pi, Rock Pi, etc.
- **Older x86 PCs repurposed with Linux** — even a spare 10-year-old PC running a lightweight Linux distro works well
- **Virtual machines** — works if you pass through a dedicated USB-to-Ethernet adapter or bridged NIC to the Linux guest

### What You Need

| Item | Notes |
|------|-------|
| Linux host | Any computer running Linux (laptop, desktop, mini PC, server, thin client, or SBC) |
| Two network paths on the host | One for internet access (Wi-Fi, a second ethernet port, or phone tethering) and one wired ethernet port (built-in or USB-to-Ethernet) dedicated to the old computer |
| Ethernet cable | Standard Cat 5e/Cat 6 straight-through cable |
| The old computer | Any machine with a working ethernet port and a browser with proxy settings |

### Step 1 — Install Rewind-Proxy on the Linux Host

```bash
git clone https://github.com/jstubbins98-netize/Rewind-Proxy.git
cd rewind-proxy/rewind-proxy
chmod +x setup.sh
./setup.sh
```

`setup.sh` checks for Python 3.10+, creates a local virtual environment in `./venv`, and installs the Python dependencies.

> Rewind-Proxy installs `dnsmasq` (and `iproute2`/`iproute` if missing) automatically when running as root. Supported package managers are `apt`, `dnf`, `yum`, `zypper`, `pacman`, and `apk`.

### Step 2 — Run the Proxy (as root for full auto-setup)

```bash
sudo ./venv/bin/python run.py
```

Running as `root` lets the proxy:
- Assign a static IP (`192.168.100.1`) to the selected Linux ethernet interface automatically
- Start a dedicated `dnsmasq` instance to hand out IP addresses via DHCP (without disabling any system-wide `dnsmasq` service)

If you have multiple wired ports (or a USB-to-Ethernet dongle), you can pick the exact port with `--interface`:

```bash
ip link                                      # list interface names
sudo ./venv/bin/python run.py --interface enp3s0
```

If you run **without** `sudo`, the proxy still works, prints the `ip` commands you need to run manually, and displays them on the home page.

On startup you will see:

```
============================================================
  Rewind-Proxy started  (local network — make sure port is not firewalled)

  Open this URL in any browser:
  >>> http://192.168.100.1:8080/ <<<

  — OR — configure your old browser's proxy settings:
  Proxy host : 192.168.100.1
  Proxy port : 8080
  Then browse any http:// URL normally.
============================================================
  Linux ethernet setup enabled on eth0.
  Connect your old computer to that ethernet port.
  The home page will show live setup instructions.
============================================================
```

### Step 3 — Connect the Old Computer to the Linux Host

Plug one end of the ethernet cable into the **old computer's network port** and the other end into the **selected ethernet port on your Linux host**.

If `dnsmasq` is running, the old computer will get an IP address automatically (in the range `192.168.100.10`–`192.168.100.50`). If not, set the old computer's TCP/IP settings manually:

| Setting | Value |
|---------|-------|
| IP address | `192.168.100.2` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.100.1` |
| DNS server | `8.8.8.8` |

**Where to find TCP/IP settings on old systems:**

- **Windows 95/98/ME** — Control Panel → Network → TCP/IP (for the ethernet adapter) → Properties
- **Windows XP** — Control Panel → Network Connections → Local Area Connection → Properties → TCP/IP
- **Mac OS 8/9** — Apple menu → Control Panels → TCP/IP → set "Connect via" to Ethernet, "Configure" to Manually
- **Mac OS X 10.2–10.5** — System Preferences → Network → Built-in Ethernet → TCP/IP tab

The home page at `http://192.168.100.1:8080/` will show a green **"Old computer connected"** banner once it detects the device on the network.

### Step 4 — Configure the Old Browser's Proxy Settings

In the old browser, set the **HTTP proxy** to the Linux host's private ethernet IP address:

| Field | Value |
|-------|-------|
| HTTP Proxy host | `192.168.100.1` |
| Port | `8080` |

**Browser-specific instructions:**

- **Netscape Navigator 4.x** — Edit → Preferences → Advanced → Proxies → Manual proxy configuration → HTTP Proxy
- **Internet Explorer 5/6** — Tools → Internet Options → Connections → LAN Settings → check "Use a proxy server" → enter host and port
- **Internet Explorer 3/4** — View → Options → Connection → Connect through a proxy server
- **Opera 7/8** — Tools → Preferences → Advanced → Network → Proxy servers → HTTP
- **iCab (Mac)** — Edit → Preferences → Network → Proxies
- **Mac IE 5** — Edit → Preferences → Network → Proxies

### Step 5 — Browse

With the proxy configured, type any `http://` URL in the old browser's address bar and press Enter. Rewind-Proxy will find and serve archived captures from the Wayback Machine.

You can also open the **home page** directly:

```
http://192.168.100.1:8080/
```

From there, use the form to browse to any site and choose any date from 1996 onwards. Quick links take you straight to classic 1990s/2000s websites.

### Running at Boot (optional)

To start Rewind-Proxy automatically when your Linux host powers on, create a `systemd` service (replace `/path/to/rewind-proxy` with the actual directory containing `run.py`):

**Normal mode** (home page enabled):

```bash
sudo nano /etc/systemd/system/rewind-proxy.service
```

```ini
[Unit]
Description=Rewind-Proxy
After=network.target

[Service]
ExecStart=/path/to/rewind-proxy/venv/bin/python /path/to/rewind-proxy/run.py
WorkingDirectory=/path/to/rewind-proxy
Restart=on-failure
User=root

[Install]
WantedBy=multi-user.target
```

**Headless mode** (recommended for an always-on Linux host — no web UI overhead):

```ini
[Unit]
Description=Rewind-Proxy (headless)
After=network.target

[Service]
ExecStart=/path/to/rewind-proxy/venv/bin/python /path/to/rewind-proxy/run.py --headless
WorkingDirectory=/path/to/rewind-proxy
Restart=on-failure
User=root

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable rewind-proxy
sudo systemctl start rewind-proxy
```

---

## Using the Home Page (Direct Mode)

If the old browser can reach the Linux host but you'd rather not configure proxy settings, open the home page directly:

```
http://192.168.100.1:8080/
```

Use the **URL form** to enter any site address and pick a date. The page is served directly through the proxy — the old browser never needs proxy settings configured, and the address bar never shows `archive.org` URLs.

---

## Multiple Results for the Same URL (Snapshot Chooser)

When you request a website URL, Rewind-Proxy queries the Wayback Machine CDX API for successful (`HTTP 200`) exact-URL captures. What happens next depends on how many captures exist:

| Result | What Rewind-Proxy does |
|--------|------------------------|
| **Multiple captures found** | Displays the **"Which archived page would you like to visit?"** chooser page with clickable links to each capture |
| **Exactly one capture found** | Opens that archived page directly without showing a chooser |
| **No captures found** | Shows a `404` page explaining that no successful archived captures exist for that URL |
| **Wayback search unavailable** | Shows a `502` error page so you can retry, rather than falsely claiming nothing is archived |

### What the chooser page includes

The chooser is written in plain HTML 3.2 with no JavaScript or automatic refresh so any 1990s/2000s browser can read and scroll it reliably:

- **Nearest-date shortcut** — a link at the top to jump straight to the capture closest to the date you picked on the home page (or the default date if none was specified)
- **Dated capture list** — up to **50 captures per page**, ordered oldest first, showing each capture's full UTC date and time alongside the archived URL
- **Pagination** — **More captures** and **Previous captures** links to step through long histories without overloading old browsers
- **In-proxy links** — every capture link points to `/r?url=...` on Rewind-Proxy, so clicking a capture opens it directly without leaving the proxy or showing the chooser a second time

### When the chooser appears (and when it stays out of the way)

- **Triggers on:** new URLs submitted through the home-page form (`/go`) and new top-level `http://` page requests in browser-proxy mode, including when running with `--headless`.
- **Does not trigger on:** images, stylesheets, scripts, and other page subresources, or links clicked inside an already-selected archived page (which stay within that chosen snapshot).

---

## Headless Mode

Headless mode disables the home page, quick links, and setup guide. The proxy still works in full; configure the old browser's proxy settings and browse normally. The only thing served at `/` is a brief plain-text status block. Snapshot selection pages remain available when a URL has multiple archived captures.

```bash
./venv/bin/python run.py --headless
sudo ./venv/bin/python run.py --headless
```

**Startup banner in headless mode:**

```
============================================================
  Rewind-Proxy started  [HEADLESS]  (local network...)

  Web UI disabled. Configure your browser's proxy settings:
  Proxy host : 192.168.100.1
  Proxy port : 8080

  Status endpoint: http://192.168.100.1:8080/
============================================================
```

**Status endpoint (`/`)** — a monitoring tool or `curl` can hit this to confirm the proxy is alive:

```
Rewind-Proxy [headless]  (local network — make sure port is not firewalled)
Time          : 2026-08-07 21:00:00 UTC
Proxy host    : 192.168.100.1
Proxy port    : 8080
Linux ethernet: old computer connected at 192.168.100.12
```

**`/setup`** — returns brief plain-text proxy connection details instead of the full HTML guide.

**Everything else is unchanged** — `/go`, `/r`, and standard browser proxy mode all work exactly as in normal mode. The only difference is that the old computer cannot use the form-based home page and must have browser proxy settings configured.

### When to use headless mode

| Scenario | Recommendation |
|---|---|
| Dedicated Linux host (mini PC, SBC, thin client, or server) running as an always-on background service | **Headless** — no UI overhead, status endpoint still works for `curl` health checks |
| Linux desktop, laptop, or SBC with a monitor where you occasionally want to use the home page | Normal mode |
| Laptop or desktop running Rewind-Proxy for a one-off session | Normal mode |
| Automated/scripted deployment where you want minimal attack surface | **Headless** |

---

## Architecture

### File Overview

| File | Purpose |
|------|---------|
| `run.py` | Entry point — argument parsing, server startup, Linux ethernet wizard init |
| `proxy.py` | HTTP server, request routing, two modes (direct + browser-proxy) |
| `rewriter.py` | HTML/CSS rewriter — rewrites links, strips Wayback toolbar, adds info bar |
| `wayback.py` | Wayback Machine client — snapshot search, resolution, HTTP fetching |
| `snapshot_page.py` | HTML snapshot chooser when a URL has multiple archived captures |
| `pi_setup.py` | Linux ethernet wizard — safe interface selection, network config, DHCP, ARP monitor |
| `config.py` | All tuneable constants |

### Two Usage Modes

**Direct mode** — browser opens the proxy's home page URL or a `/go?url=...` link directly. All pages are served from `/r?url=<encoded-wayback-url>` endpoints. Every link in every page is rewritten to `/r?url=...` so the browser stays on the proxy server and the address bar never shows `archive.org`.

**Browser proxy mode** — browser's HTTP proxy settings point to the Linux host. The browser sends `GET http://apple.com/ HTTP/1.0` directly to the proxy. The proxy resolves this to a Wayback snapshot (or presents the snapshot chooser for new page URLs), fetches it, and rewrites all links as root-relative `/r?url=...` paths. When the browser follows a link, the path resolves back to the proxy regardless of which host the current page came from.

Both modes share the same underlying fetch-and-rewrite pipeline.

### What Gets Stripped

- Wayback Machine toolbar JavaScript (`wombat.js`, `__wm.*`, `analytics.archive.org`)
- Wayback banner CSS (`web-static.archive.org/static/css/banner-styles.css`, `iconochive.css`)
- Wayback toolbar HTML elements (IDs: `wm-ipp-base`, `wm-ipp`, `donato`, `wm-tb`)
- Modern HTTP response headers: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options`, `Feature-Policy`, `Permissions-Policy`, CORS headers
- `Content-Encoding: gzip` (the proxy decompresses transparently; forwarding this header causes Safari to crash with "cannot decode raw data")

---

## Troubleshooting

**Old browser says "Unable to connect" or the proxy just hangs**
- Check the ethernet cable is plugged in at both ends.
- Confirm the old computer has an IP address in the `192.168.100.x` range.
- Verify the proxy host/port in the browser's settings matches `192.168.100.1:8080`.
- Try pinging `192.168.100.1` from the old computer to confirm the link is up.
- If your Linux host runs a firewall (`ufw`, `firewalld`, `nftables`), make sure TCP port `8080` (and UDP ports `67`/`68` for DHCP) are allowed on the private ethernet interface.

**Ethernet wizard says "No safe wired ethernet interface found"**
- Rewind-Proxy refuses to overwrite the interface carrying your Linux host's default internet route.
- Make sure your host's internet connection uses Wi-Fi or a separate network adapter, leaving one wired port free for the old computer.
- If you have multiple wired ports (such as a built-in NIC plus a USB-to-Ethernet adapter), specify the one you want with `--interface NAME`.

**Pages load but images are missing**
Normal — the Wayback Machine only archived what its crawler found. Not every image from every page was captured.

**Safari / old Mac browser says "cannot decode raw data"**
This is the gzip `Content-Encoding` header bug. It was fixed in this proxy — make sure you are running the latest version.

**Browser shows a blank page or "This page cannot be displayed"**
Some pages are very large or have encoding the old browser can't handle. Try a different date — earlier snapshots are often simpler and lighter.

**Address bar shows `web.archive.org` URLs**
Make sure you are running the latest version of the proxy. Old versions used a different link rewriting strategy; the current version keeps all links on the proxy's own address.

**`dnsmasq` fails to start**
Install `dnsmasq` using your Linux distribution's package manager (for example `sudo apt install dnsmasq`, `sudo dnf install dnsmasq`, or `sudo pacman -S dnsmasq`). Rewind-Proxy launches its own `dnsmasq` instance with `--port=0` (DHCP only, no DNS) so it does not conflict with `systemd-resolved` on port 53, though another DHCP server already bound to UDP port 67 on the same interface will still conflict.

---

## Limitations

- **No HTTPS tunnelling** — `CONNECT` is not supported. Old browsers must use `http://` URLs. The proxy handles all TLS internally so this is not a problem for browsing archived sites.
- **No JavaScript execution** — the proxy does not run JavaScript. Pages that relied on JS for their content will appear incomplete, but that is true in the original old browsers too.
- **POST forms** — work for a single submission, but session state (cookies, login sessions) may not persist correctly across pages.
- **Very large pages** — truncated at 10 MB (configurable in `config.py`).
- **Some sites were never archived** — if the Wayback Machine has no snapshots for a URL, the proxy returns an error page.

---

## Licence

MIT — see `LICENSE` for details.
