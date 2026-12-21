### Hey, I'm Zer0CooL-ZA 👋

Systems engineer with 12+ years in IT. At work it's infrastructure and endpoints: Microsoft 365, Entra ID, Intune, Defender, Azure, VMware, Veeam and a lot of monitoring. Outside work I build way too much stuff at home, and game when I'm not breaking something. If it can be self-hosted, automated, debloated or fixed, I've probably had a go at it.

**🎓 Certs:** AZ-104 Azure Administrator · VMware VCP-DCV · AI-900 · AWS · Fortinet

**🖥️ The homelab**

An old Dell XPS 15 running Proxmox on ZFS, turned into a whole data centre:

- **My own web console** (written in Go) to run the lab: machines, stacks, backups, patching, alarms, and a 3D city where every VM is a tower that lights up with traffic
- **Hack lab:** Kali, vulnerable targets, OPNsense firewall, Wazuh watching it all, plus a honeypot that turns the city red if anything touches it
- **Kubernetes** with k3s and Argo CD, **monitoring** with Prometheus, Grafana, Zabbix and LibreNMS, **Uyuni** for patching
- **TrueNAS**, Proxmox Backup Server, Caddy with real HTTPS certs, Tailscale for getting in from anywhere
- **Media and home:** Jellyfin and Plex with GPU transcoding, Immich, Paperless, Home Assistant
- **Fun stuff:** a GPU-passthrough gaming VM, an OpenTTD server, a retro arcade with RomM, and a museum of odd operating systems (Haiku, ReactOS, FreeDOS, 9front)

**🌐 Networking**

- A home services box: ad-blocking DNS, VPN-only apps, monitoring and a dashboard, all in Docker Compose behind one HTTPS front door
- A Docker stack for a Synology NAS with a VPN kill switch
- A Wi-Fi 7 travel router with AdGuard Home and WireGuard, so hotel Wi-Fi isn't a problem
- NetBox to keep track of all of it

**🎮 Gaming**

On Steam since September 2003, two days after it launched. 23 years and 500+ games later, I play on:

- **CPU:** Intel Core i7-14700
- **GPU:** NVIDIA GeForce RTX 5070 Ti
- **RAM:** 32 GB DDR5
- **Storage:** 3 TB of SSD (2 TB NVMe + 2 × 500 GB SATA)
- **Screens:** AOC 34" ultrawide (3440×1440, 240 Hz) + AOC 27" 1440p

**Projects**

- 🖼️ **[windows-spotlight-fix](https://github.com/Zer0CooL-ZA/windows-spotlight-fix)**: Spotlight's "Learn about this picture" kept switching me to the stock images. Turns out Spotlight sometimes only downloads 3 images instead of 4. This fixes it automatically.
- 📺 **[firetv-debloat](https://github.com/Zer0CooL-ZA/firetv-debloat)**: Amazon's Fire TV home screen is mostly ads. This turns off the telemetry, ads and Amazon extras over ADB (no root, nothing uninstalled, all reversible), sets up the Projectivy launcher, and shows how to block ads with DNS. One command re-applies it after a Fire OS update.
- 🗄️ **[synology-vpn-stack](https://github.com/Zer0CooL-ZA/synology-vpn-stack)**: Sonarr, Radarr, Prowlarr and qBittorrent on a Synology NAS, with everything that touches the internet locked behind a PIA VPN with a kill switch. If the VPN drops, those apps go offline instead of leaking your home IP. One Container Manager project, a guided installer, a boot script that brings it all back after DSM updates, and a dashboard.

More of the above coming here as I tidy it up. If something helps you out, drop a ⭐. If it doesn't, open an issue and I'll take a look.
