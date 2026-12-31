# Homelab: Self-Hosted Media Server
 
I'm building a small Linux server at home to stream my own media with [Jellyfin](https://jellyfin.org), and securing it the way I would a real service. I'm using it to practice Linux administration, containers, networking, and security, and I document each session, including what went wrong.
 
**Current status:** Ubuntu Server is installed, updated, and managed over SSH. Next up is Jellyfin in Docker.
 
## Hardware
 
| Part | Details |
| --- | --- |
| Server | Lenovo ThinkCentre M920q Tiny: Intel Core i5-8500T, 16 GB RAM, 256 GB NVMe SSD |
| Operating system | Ubuntu Server 26.04.1 LTS |
| Switch | TP-Link TL-SG108E, 8-port gigabit with VLAN support |
| Network | TP-Link Deco BE11000 mesh system |
 
## Network layout
 
```mermaid
flowchart LR
    Internet --> Router --> Mesh[Deco mesh] --> Switch[TL-SG108E switch] --> Server[ThinkCentre server]
    Laptop -. SSH over Wi-Fi .-> Mesh
```
 
## Roadmap
 
| Phase | Focus | Status |
| --- | --- | --- |
| 1 | Check the hardware and BIOS | Done |
| 2 | Install Ubuntu Server and set up SSH | Done |
| 3 | Document the project with Git and GitHub | Done |
| 4 | Run Jellyfin in Docker | Next |
| 5 | Add media storage | Planned |
| 6 | Set up libraries, users, and hardware transcoding | Planned |
| 7 | Harden it: SSH keys, firewall, automatic updates, tested backups | Planned |
| 8 | Add secure remote access without opening router ports | Planned |
| 9 | Segment the network with VLANs | Planned |
 
## Session logs
 
- [Session 1 (Dec 25–27, 2026): Building the server](docs/sessions/2026-12-27-session-01.md)
 
## Repo layout
 
- `docs/sessions/`: what I did each session, with problems, fixes, and lessons learned
- `screenshots/`: images used in the session logs
