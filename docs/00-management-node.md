# Phase 0: Management node

A retired 8 GB lab PC became a headless server that hosts the whole stack in Docker.

## What was built
- Ubuntu Server 26.10, no desktop, static IP `192.168.1.20/16`, gateway `192.168.1.1`
- 8 GB swap file, Docker Engine and the Compose plugin
- DNS A records on the DC (`fleet`, `sso`, `velo`, later `itsm`, `vpn`) pointing to the node
- Caddy as the reverse proxy with its **internal CA**, so every tool gets HTTPS on its own hostname
- Caddy's root CA published to AD with `certutil -dspublish`, so every domain PC trusts it (simpler than a GPO on Server Core)

## Memory budget (8 GB)
| Service | Approx. RAM |
|---|---|
| Fleet + MySQL + Redis | 1.5 GB |
| Keycloak (heap capped at 768 MB) | 1 GB |
| Velociraptor server | 0.3 GB |
| Caddy | 0.05 GB |
| Ubuntu Server base | 0.5 GB |
| **Total** | ~3.4 GB, ~4.5 GB headroom |

## Fixes along the way
- The DC's only DNS forwarder was a dead VirtualBox NAT address left from when the VM used NAT. Replacing it with `8.8.8.8` and `1.1.1.1` fixed internet DNS for every domain PC.
- The server itself uses public DNS, so it keeps working when the DC VM is off.
- The lab network is `192.168.0.0/16`, not `/24`.

Base compose file: [`configs/docker-compose.base.yml`](../configs/docker-compose.base.yml)
