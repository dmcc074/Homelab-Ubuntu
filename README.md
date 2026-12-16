# Homelab-Ubuntu

Self-hosted home server on Ubuntu and Docker Compose: photo backup, media streaming, workflow automation, reverse proxy and uptime monitoring, with Tailscale remote access and no port forwarding.

I built this server from spare PC parts to replace paid cloud services and to learn how to run real infrastructure. It runs on Ubuntu Server with Docker Compose. I reach it through Tailscale, so no ports are open to the internet. This repo holds the cleaned-up configuration, the reasons behind the main decisions, and the problems I solved along the way.

## Server specification

| Part | Details |
| --- | --- |
| CPU | Intel Core i5-8600K |
| RAM | 8 GB DDR4 |
| GPU | Integrated graphics |
| PSU | GameMax 400 W, 80+ Bronze |
| OS | Ubuntu Server |

## Architecture

```mermaid
flowchart LR
  devices["My devices"] --> tailscale["Tailscale"]
  tailscale --> proxy["Nginx Proxy Manager"]
  proxy --> home
  proxy --> immich
  proxy --> jarvis
  subgraph jarvis["agency-jarvis"]
    n8n["n8n"]
    hermes["Hermes"]
  end
  subgraph immich["immich"]
    server["Immich server"]
    ml["Machine learning"]
    db["PostgreSQL"]
    cache["Redis"]
  end
  subgraph home["home-services"]
    jellyfin["Jellyfin"]
    portainer["Portainer"]
    kuma["Uptime Kuma"]
  end
```

My devices connect to the server over Tailscale. Nginx Proxy Manager then sends each readable subdomain to the right container.

## Services

| Service | What it does | Stack |
| --- | --- | --- |
| n8n | Runs the workflows behind Jarvis, the automation engine I'm building for my web agency | [agency-jarvis](stacks/agency-jarvis/compose.yml) |
| Hermes | AI agent that runs alongside n8n | [agency-jarvis](stacks/agency-jarvis/compose.yml) |
| [Immich](https://github.com/immich-app/immich) | Backs up and searches my photos. The setup is based on the project's own compose file | [immich](stacks/immich/compose.yml) |
| Jellyfin | Streams media to my devices | [home-services](stacks/home-services/compose.yml) |
| Nginx Proxy Manager | Gives each service a readable address | [home-services](stacks/home-services/compose.yml) |
| Uptime Kuma | Shows when a service goes down | [home-services](stacks/home-services/compose.yml) |
| Portainer | Manages containers from the browser | [home-services](stacks/home-services/compose.yml) |

## Decisions

### Tailscale instead of port forwarding

- **Options:** open ports on my router, or reach the server over a private network.
- **Choice:** Tailscale. My Cloudflare domain is only there to give services readable names.
- **Trade-off:** every device needs Tailscale installed, so I can't simply send someone a link.

### Immich instead of Google Photos

- **Options:** keep paying Google for photo storage, or host my photos myself.
- **Choice:** Immich, so I could stop paying for cloud storage.
- **Trade-off:** backups are now my job. Immich's docs also recommend 8 GB of RAM, which is all this server has, and the other stacks share it.

## Problems I solved

### A new user had more access than it needed

- **Problem:** I created a new user and found it had root access it didn't need. Anyone who got into that account could have taken over the whole server.
- **Cause:** I gave it the wrong permissions when I set it up.
- **Fix:** I removed its root access and limited it to the files it needs.

### Long file syncs stopped partway through

- **Problem:** large syncs died when my SSH session dropped.
- **Cause:** the sync was running inside that session, so it ended when the connection did.
- **Fix:** I run long jobs in `tmux`, which keeps them going on the server after a disconnect.

## Running a stack

```bash
cd stacks/<name>
cp .env.example .env    # then fill in real values
docker compose up -d
```

These files are a cleaned copy of selected services from a running system. Domains, addresses and credentials are placeholders.
