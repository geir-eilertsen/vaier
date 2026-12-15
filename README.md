<div align="center">
  <img src="docs/logo.svg" width="80" alt="Vaier logo"/>
</div>

# Vaier

[![Docker Pulls](https://img.shields.io/docker/pulls/geireilertsen/vaier)](https://hub.docker.com/r/geireilertsen/vaier)
[![Java](https://img.shields.io/badge/Java-21-orange)](https://openjdk.org/projects/jdk/21/)

**Vaier** (Norwegian for *wire*, said **VY-er**) is the glue for your homelab: one server on the internet, your machines at home behind WireGuard, and every service one click from its own HTTPS address and login.

![Vaier's Topology view](web/img/topology.jpg)

## What it does

| Feature | In short |
|---------|----------|
| **VPN fleet** | Servers, LAN devices, phones and laptops join one WireGuard network; the Vaier app joins with a four-digit code. → [Networking](docs/NETWORKING.md) |
| **Publishing** | Any container becomes an HTTPS site in one click, behind one wildcard DNS record you make once. → [Networking](docs/NETWORKING.md#publishing-a-service) |
| **Sign-in & access** | Start with a first-run password, add Google or GitHub later, and choose who opens each service. → [Auth](docs/AUTH.md) |
| **Devices** | Every device at each house, listed under that house on the Fleet and online or offline, on the MQTT broker for home automation, with a message on your phone when a stranger joins. → [Networking](docs/NETWORKING.md#devices-on-your-networks) |
| **Edge protection** | Traefik and CrowdSec turn scanners away, and Vaier says who and why. → [Networking](docs/NETWORKING.md#edge-hardening) |
| **Explorer** | Files, containers, disks and backups across every machine in one place, opening on what needs you. → [Explorer](docs/EXPLORER.md) |
| **Map & Topology** | Your sites, tunnels and known Wi-Fi spots on a map, or as one picture. Nobody is tracked. → [Explorer](docs/EXPLORER.md#topology) |
| **Phone positions** | The Vaier app tells Vaier's built-in MQTT broker where your phone is, only when it moves or changes Wi-Fi. → [Networking](docs/NETWORKING.md#phone-positions) |
| **Web terminal** | A persistent SSH shell to any machine in the browser, still there while Vaier itself is down; credentials stay on the server. → [Explorer](docs/EXPLORER.md#web-terminal) |
| **Claude Code list** | Every folder where you used Claude Code, on any machine, with **Continue here** to pick the conversation up again. → [Explorer](docs/EXPLORER.md#claude-code) |
| **Backups** | Pick a backup server, then tick what matters and press **Back up**; archives stay readable even without Vaier. → [Backup](docs/BACKUP.md) |
| **Alerts** | Disk forecasts, stopped containers, failing certificates, image and OS updates — sent to the Vaier app on your phone or PC only when something is wrong, and an optional outside ping for when Vaier itself stops. → [Monitoring](docs/MONITORING.md) |
| **Tool server** | Lend your fleet's reads to your own assistant over MCP, read-only and only for an admin. → [Advanced](docs/ADVANCED.md#tool-server) |

## Quick start

You need an x86-64 (amd64) Linux server with a public IP (any small VPS with 2 GB of RAM will do), TCP 22, 80, 443 and UDP 51820 open, and a domain you control.

**1. Run the installer** on the server — no git clone:

```bash
curl -fsSL https://raw.githubusercontent.com/geir-eilertsen/vaier/main/install.sh | bash
```

It installs into `/docker/vaier`, asks for your domain, email and time zone, and offers to install Docker.

**2. Make one DNS record** if the installer asks for it: `*.yourdomain.com  A  <this server's IP>`. It covers every service you will ever publish.

**3. Start Vaier and sign in.** Say yes when the installer offers to start Vaier. It prints your first-run password; the first person to sign in becomes the admin.

Then add your machines from the **Explorer**. Installer details and running without a terminal: [Advanced](docs/ADVANCED.md#the-installer).

## Updating

Run the same installer again in Vaier's folder, or press **Settings → Update Vaier**, which rolls back if the new version doesn't come up. To update by hand, re-run the installer, then `docker compose pull && docker compose up -d`. → [Monitoring](docs/MONITORING.md#updating-vaier-itself)

## Removing Vaier

```bash
curl -fsSL https://raw.githubusercontent.com/geir-eilertsen/vaier/main/uninstall.sh | bash
```

It lists everything it will remove and asks first. Works even if you already deleted the install folder.

## More

- [How it fits together](docs/NETWORKING.md) · [Advanced settings](docs/ADVANCED.md) · [Issues](https://github.com/geir-eilertsen/vaier/issues)

## Disclaimer

Vaier is a personal homelab tool provided as-is; use it at your own risk. Running it exposes infrastructure to the internet, and you are responsible for what you deploy. It comes with no warranty of any kind, and its authors are not liable for any damage or loss from using it.

## Attribution

IP geolocation on the map is provided by [DB-IP](https://db-ip.com), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
