# homelab-skynet

Documentation and configs for my home lab — a small multi-node cluster built around three Raspberry Pi boards, a NAS, and an isolated test network, tied together over Tailscale.

> Note: this repo is primarily **documentation and configuration reference** for a real, running lab — not a one-click deploy. It reflects the actual architecture as built, evolving since mid-2025.

## Topology

| Node | Hardware | Role |
|---|---|---|
| `skynet-01` | Raspberry Pi 5 | Kali Linux, Snort (IDS), Ollama (local LLM inference) |
| `skynet-02` | Raspberry Pi 3 | Docker + Portainer, Caddy + nginx — hosts [ghostqueencollective.com](https://ghostqueencollective.com) |
| `skynet-03` | Raspberry Pi Zero 2 W | Pi-hole (network-wide DNS ad-blocking) |
| `skynet-nas` | Samsung T7 (USB) | LUKS-encrypted Samba share |
| `lab-net` | EA6700 router | Isolated network segment for pentest/lab traffic, kept separate from home LAN |

All nodes are mesh-connected via **Tailscale**, so any node is reachable from any other regardless of which physical network it's actually sitting on — this is also what made this week's Pro1X kernel build workflow possible (build machine, phone, and Pi all talking to each other regardless of physical location).

## Services

### skynet-01 (Pi 5)
- **Kali Linux** base OS
- **Snort** — network intrusion detection, watching lab-net traffic
- **Ollama** — local LLM inference for lab-based experimentation (separate from the [hermes-pro1x](../hermes-pro1x) remote-inference setup, which targets a laptop instead)

### skynet-02 (Pi 3)
- **Docker + Portainer** — container management
- **Caddy** (reverse proxy, automatic HTTPS) → **nginx** — serving the GQC website
- Migrated here from Netlify after hitting free-tier traffic limits; deploy workflow uses a dedicated SSH key (`id_ed25519_gqc`)

### skynet-03 (Pi Zero 2 W)
- **Pi-hole** — DNS-level ad/tracker blocking for the whole home network

### skynet-nas
- Samsung T7 external SSD, full-disk LUKS encryption, exposed via Samba for network file access

## Network segmentation

`lab-net` (EA6700) is deliberately isolated from the main home network — pentest/lab traffic (including this week's NetHunter monitor-mode and HID testing) stays contained rather than touching production home devices.

## Why this exists

Built as the infrastructure backbone for [Ghost Queen Collective](https://ghostqueencollective.com) (self-hosted site, no third-party hosting dependency) and as a genuine hands-on cybersecurity lab — IDS monitoring, network segmentation, container orchestration, and DNS-layer filtering are all things better learned by running them continuously than reading about them once.

## Status

Actively running, evolving since mid-2025. Config files and setup notes to be added incrementally as I document each service properly.
