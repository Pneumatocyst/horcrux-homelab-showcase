# HORCRUX Homelab

**December 7 follow-up:** All 13 waiting container updates are applied, with no rollbacks. The backup server's tailnet page, broken since the reinstall, works again. See the [follow-up record](docs/audits/2026-12-07.md).

**December 6 update:** The backup server is back in service on a replacement disk, with nightly copies and a SMART baseline watch. New this month: phone alerts with a hypervisor watchdog, a media request panel, a container update center with automatic rollback, and assistant actions that require explicit confirmation. See the [December record](docs/audits/2026-12-06.md).

**November 13 hardware hold (resolved December 2):** A separate physical PBS server is integrated with Imagined, Harry, Prometheus and Grafana, but its first verification exposed uncorrectable disk reads and eight pending sectors. New PBS writes and schedules are paused; existing USB backups remain enabled. The host now reports 31.2 GiB usable RAM. See the [backup-server record](docs/audits/2026-11-13-backup-server.md).

**Later November 12 update:** SMART monitoring is restored for the system NVMe and backup HDD. The media SSD still has incomplete SMART coverage. See the [repair record](docs/audits/2026-11-12.md#smart-monitoring-repair--later-on-november-12).

**A Proxmox compute node with an independent physical backup server, run like a small production environment:** documented, monitored, recoverable, and changed one verified step at a time.

[![Proxmox VE](https://img.shields.io/badge/Proxmox_VE-9.3-111827?logo=proxmox&logoColor=white)](docs/architecture.md)
[![Docker Compose](https://img.shields.io/badge/Docker_Compose-13_projects-111827?logo=docker&logoColor=white)](docs/architecture.md#service-layout)
[![Prometheus](https://img.shields.io/badge/Prometheus-Blackbox-111827?logo=prometheus&logoColor=white)](docs/monitoring.md)
[![Grafana](https://img.shields.io/badge/Grafana-Command_Center-111827?logo=grafana&logoColor=white)](docs/monitoring.md#grafana-command-center)
[![Tailscale](https://img.shields.io/badge/Access-Tailscale_only-111827?logo=tailscale&logoColor=white)](docs/architecture.md#access-model)

This repository is the public, sanitized portfolio view of HORCRUX. It shows how the lab is built and operated. Real addresses, hostnames, credentials, and private configuration are kept out on purpose (see [SECURITY.md](SECURITY.md)).

## At a glance

| Layer | What runs there |
| --- | --- |
| Host | HP EliteDesk 800 G3 Mini (i5-6500T), Proxmox VE, LVM-thin on NVMe |
| Services VM | Ubuntu Server 26.04 LTS running 26 containers in 13 Compose projects, updated through a health-checked update center with automatic rollback |
| Local AI | Debian LXC running Ollama (Qwen 3.5 9B) behind an authenticated bridge |
| Dashboard | **HorcruX Imagined**: a custom web dashboard with a built-in local AI assistant, a scoped Proxmox view, backup status, phone alerts, media requests, and confirmed actions (restart, back up, update) |
| Kiosk | **HorcruX Orbit**: a live 3D observatory of guests, services, and network flows on a physical portrait monitor |
| Backup server | Separate physical PBS host; rebuilt on a replacement disk (December 1); nightly second copy with a SMART watch |
| Monitoring | Prometheus, Blackbox Exporter, Node Exporter, cAdvisor, Grafana, and a physical kiosk display |
| DNS | AdGuard Home for the LAN and every tailnet device, with a real DNS-resolution probe |
| Media and cloud | Jellyfin and Nextcloud, both private |
| Workstation | Fedora 44 desktop VM over RDP |
| On-demand | OctoPrint VM for 3D printing, off unless printing |
| Access | Private LAN and Tailscale access; router forwarding and tailnet ACLs were not re-audited. |

```mermaid
flowchart TD
    Client[Authorized device] --> TS[Tailscale]
    TS --> Host[Proxmox VE host]
    Host --> VM100[VM 100<br/>Services / Docker]
    Host --> CT101[CT 101<br/>Local AI]
    Host --> VM400[VM 400<br/>Orbit kiosk]
    Host --> VM300[VM 300<br/>Fedora workstation]
    Host -.-> VM200[VM 200<br/>OctoPrint, on demand]
    VM100 --> Imagined[HorcruX Imagined]
    Imagined --> CT101
    VM100 --> Mon[Prometheus + Grafana]
    VM100 --> Orbit[HorcruX Orbit]
    Mon --> Orbit
    Orbit --> VM400
```

## What this project demonstrates

- **Virtualization:** guest sizing, dependency-ordered autostart, memory ballooning, iGPU passthrough, snapshot discipline
- **Containers:** a consistent one-folder-per-service Compose layout, pinned project names, safe migrations with rollback
- **Monitoring:** black-box probes for core user-facing services, including a real DNS lookup, a token-protected API counted as healthy on `401`, and a maintenance-aware Nextcloud check
- **Observability UX:** a Grafana command center with a service timeline, 7-day uptime SLO tiles, and hardware thresholds
- **Change management:** snapshot, then one change, then validate, then verify, with rollback kept as a separate step
- **Recovery:** reboot rehearsals, restore runbooks, a backup tier rebuilt after a drive failure, and honest tracking of backup gaps
- **Least privilege:** a dashboard Proxmox token that can read everything but power-cycle only one on-demand VM, with the TLS certificate pinned
- **Documentation:** a public sanitized repo, a private operational record, and a printable binder

## Read next

| Document | What's inside |
| --- | --- |
| [Architecture](docs/architecture.md) | Guests, boot order, service layout, access model |
| [Monitoring](docs/monitoring.md) | Probe design, custom Blackbox modules, Grafana layout |
| [Operations](docs/operations.md) | Change workflow, maintenance schedule, backup strategy and current status |
| [Case study: September 2026 reorganization](case-studies/2026-09-reorganization.md) | Simplifying the whole environment without downtime surprises |
| [Case study: October 2026, backups and Orbit](case-studies/2026-10-backups-and-orbit.md) | Rebuilding the backup tier, a least-privilege dashboard, and a live observatory kiosk |
| [Runbooks](runbooks/) | Step-by-step procedures used in practice |

## Related tools

- [horcrux-proxmox-health-check](https://github.com/Pneumatocyst/horcrux-proxmox-health-check): a read-only Bash health report for Proxmox hosts, with CI and releases
- [it-support-toolkit](https://github.com/Pneumatocyst/it-support-toolkit): cross-platform PowerShell/Bash support utilities

## Status

Live-audited November 12, 2026: 23 containers running, 16 active Prometheus scrape targets up, and the latest nightly backup completed for five scheduled guests. Selected external datasets now have a separate daily backup; full media, offsite recovery, and restore validation remain open. Media-SSD SMART coverage and deployment drift remain open; the system/backup-disk SMART daemon issue is repaired. See the [dated audit](docs/audits/2026-11-12.md) and [Operations](docs/operations.md#open-work).

## License

Documentation and examples are released under the [MIT License](LICENSE).
