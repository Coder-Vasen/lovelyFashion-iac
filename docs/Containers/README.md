# Containers Inventory — `lovelyfashion-contabo-appserver`

Central reference for every container stack deployed on `lovelyfashion-contabo-appserver` (`13.140.68.206`, Tailscale `100.80.203.27`).

> **Secrets:** Do not commit credentials here. Live development secrets are stored locally in `keys/dev-creds.txt`.

## Shared Docker Network (Swarm Overlay)

| Property | Value |
| :--- | :--- |
| **Name** | `lovely-swarm` *(replaces legacy `lovely` bridge network)* |
| **ID** | `691cox1z8czx9f751mzeg4hxd` |
| **Driver** | `overlay` (`--attachable`) |
| **Swarm Manager** | `100.80.203.27` (single-node manager) |

## Services

| Doc | Container(s) | Access URL | Exposure |
| :--- | :--- | :--- | :--- |
| [portainer.md](./portainer.md) | `portainer` | `https://portainer.lovelyfashion.in` | Tailscale only (via NPM) |
| [nginx-proxy-manager.md](./nginx-proxy-manager.md) | `nginx-proxy-manager` | `https://npm.lovelyfashion.in` | Tailscale only |
| [redis.md](./redis.md) | `redis-server` | `redis://redis-server:6379` | Internal `lovely-swarm` network |
| [rootprint.md](./rootprint.md) | `rootprint`, `rootprint-db`, `rootprint-quickwit` | `https://rootprint.lovelyfashion.in` | Tailscale only (via NPM) |
| [supabase.md](./supabase.md) | `supabase-*` (11 containers) | `https://supabase.lovelyfashion.in` | Tailscale only (via NPM) |
| [beszel.md](./beszel.md) | `beszel`, `beszel-agent` | `https://beszel.lovelyfashion.in` | Tailscale only (via NPM) |
| [lovely-fashion-suite.md](./lovely-fashion-suite.md) | `web` (2 replicas), `worker` (1 replica) | `https://pos.lovelyfashion.in` | Public (via Cloudflare Tunnel / NPM) |

## Network & Security Model

- **Public IP (`13.140.68.206`):** UFW allows **only `22/tcp`**. `DOCKER-USER` drops all new inbound traffic on `eth0` to Docker-published ports.
- **Tailscale (`100.80.203.27` / `tailscale0`):** Full access allowed in UFW. Admin subdomains use grey-cloud (DNS-only) Cloudflare `A` records pointing to `100.80.203.27`.
- **TLS for internal subdomains:** Let's Encrypt wildcard certificate (`*.lovelyfashion.in`) managed by Nginx Proxy Manager using Cloudflare DNS-01 challenge.
- **Public application:** Served outbound-only via Cloudflare Tunnel.
