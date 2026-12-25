# Nginx Proxy Manager (NPM)

Reverse proxy and wildcard SSL terminator for all **Tailscale-only** subdomains on `lovelyfashion-contabo-appserver`.

- **Stack File:** [`docker/portainer/nginx-proxy-manager.yml`](../../docker/portainer/nginx-proxy-manager.yml)
- **Official Docs:** https://nginxproxymanager.com/setup/

## Configuration

| Property | Value |
| :--- | :--- |
| **Container Name** | `nginx-proxy-manager` |
| **Image** | `jc21/nginx-proxy-manager:latest` |
| **Network** | `lovely-swarm` (`external: true`) |
| **Published Ports** | `80:80` (HTTP), `81:81` (Admin UI), `443:443` (HTTPS) |
| **Restart Policy** | `unless-stopped` |

## Persistent Volumes

- `npm-data` → `/data` (proxy hosts, users, SQLite DB, settings)
- `npm-letsencrypt` → `/etc/letsencrypt` (certificates and renewal config)

## Wildcard SSL Certificate (`*.lovelyfashion.in`)

- **Method:** Let's Encrypt **DNS-01 Challenge** via **Cloudflare** API token (`dns_cloudflare_api_token`).
- **Why:** Works with zero public HTTP ports open; auto-renews every ~60 days.
- **API Token Scope:** `Zone:DNS:Edit` on `lovelyfashion.in` only, restricted to VPS IP `13.140.68.206/32`.
- **Credential Location:** Stored locally in `keys/dev-creds.txt`.

## Configured Proxy Hosts

| Domain | Forward Target | SSL Cert | Force SSL |
| :--- | :--- | :--- | :---: |
| `npm.lovelyfashion.in` | `http://nginx-proxy-manager:81` | `*.lovelyfashion.in` | Yes |
| `portainer.lovelyfashion.in` | `http://portainer:9000` | `*.lovelyfashion.in` | Yes |
| `rootprint.lovelyfashion.in` | `http://rootprint:8282` | `*.lovelyfashion.in` | Yes |
| `supabase.lovelyfashion.in` | `http://supabase-envoy:8000` | `*.lovelyfashion.in` | Yes |

## Access

- **First-time Admin URL (Tailscale):** `http://100.80.203.27:81`
- **Default Login (change immediately):** `admin@example.com` / `changeme`
- **Normal URL (Tailscale):** `https://npm.lovelyfashion.in`
