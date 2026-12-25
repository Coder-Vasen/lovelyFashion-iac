# Portainer

Container management UI for `lovelyfashion-contabo-appserver`.

## Configuration

| Property | Value |
| :--- | :--- |
| **Container Name** | `portainer` |
| **Image** | `portainer/portainer-ce:lts` |
| **Network** | `lovely-swarm` *(also attached to legacy `lovely`)* |
| **Published Ports** | `8000:8000` (Edge Agent), `9443:9443` (HTTPS UI) |
| **Internal Port** | `9000` (HTTP UI, used by Nginx Proxy Manager) |
| **Restart Policy** | `always` / `unless-stopped` |

## Persistent Mounts

- `volume -> /data` (Portainer database, stacks, users, settings)
- `bind -> /var/run/docker.sock` (Docker daemon socket)

## Access & Reverse Proxy

- **Public URL:** Blocked by UFW & `DOCKER-USER`.
- **Direct Tailscale URL:** `https://100.80.203.27:9443`
- **Cloudflare DNS:** `A` record `portainer` → `100.80.203.27` (DNS only / grey cloud).
- **Nginx Proxy Manager Host:**
  - Domain: `portainer.lovelyfashion.in`
  - Forward: `http://portainer:9000`
  - SSL: `*.lovelyfashion.in` wildcard cert, **Force SSL** ON.

## Notes

- Port `8000` is reserved by Portainer's Edge Agent — do not bind other services (like Supabase Envoy) to host port `8000`.
