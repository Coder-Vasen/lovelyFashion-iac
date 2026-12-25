# Supabase (Self-Hosted)

Official self-hosted Supabase Docker stack deployed at **`/opt/supabase`** on `lovelyfashion-contabo-appserver`.

- **Source:** https://github.com/supabase/supabase (`docker/` directory via sparse checkout)
- **Docs:** https://supabase.com/docs/guides/self-hosting/docker
- **Deployment Method:** `docker compose up -d` in `/opt/supabase` (not an inline Portainer stack because it mounts local config files from `./volumes/`).

## Containers (11 Total)

| Container | Image | Role |
| :--- | :--- | :--- |
| `supabase-envoy` | `envoyproxy/envoy:v1.39.6` | API Gateway & Studio reverse proxy (`8080:8000`) |
| `supabase-studio` | `supabase/studio:2026.12.21-sha-0ceff90` | Dashboard UI |
| `supabase-db` | `supabase/postgres:17.6.1.136` | PostgreSQL database (`5432`) |
| `supabase-pooler` | `supabase/supavisor:2.10.6` | Connection pooler (`6543`) |
| `supabase-auth` | `supabase/gotrue:v2.200.0` | Authentication |
| `supabase-rest` | `postgrest/postgrest:v14.18` | PostgREST API |
| `supabase-storage` | `supabase/storage-api:v1.112.8` | S3-compatible object storage |
| `supabase-imgproxy` | `ghcr.io/imgproxy/imgproxy:v4.0.25` | Image transformation |
| `realtime-dev.supabase-realtime` | `supabase/realtime:v2.190.20` | Realtime subscriptions |
| `supabase-meta` | `supabase/postgres-meta:v1.1.1` | Postgres metadata API |
| `supabase-edge-functions` | `supabase/edge-runtime:v1.82.0` | Edge Functions runtime |

## Port Conflict Fix

Host port `8000` is used by **Portainer**, so `/opt/supabase/.env` was updated to:

```env
API_GW_HTTP_PORT=8080
KONG_HTTP_PORT=8080
```

## Network & Access

- **Shared Network:** All 11 Supabase containers use `lovely-swarm` as the external default network in `/opt/supabase/docker-compose.yml` (repo copy: [`docker/portainer/supabase.yml`](../../docker/portainer/supabase.yml)).
- **Cloudflare DNS:** `A` record `supabase` → `100.80.203.27` (DNS only / grey cloud)
- **NPM Proxy Host:** `supabase.lovelyfashion.in` → `http://supabase-envoy:8000` (`*.lovelyfashion.in` cert, **Force SSL** ON)

## Persistent Mounts

- `supabase-db`: bind `/opt/supabase/volumes/db/data` → `/var/lib/postgresql/data`
- `supabase-storage`: bind `/opt/supabase/volumes/storage` → `/var/lib/storage`
- `supabase-studio`: bind `/app/edge-functions`, `/app/snippets`
- `supabase-edge-functions`: bind `/home/deno/functions`, volume `/root/.cache/deno`

## Credentials

Current credentials are stored locally in `keys/dev-creds.txt` (copied from `/opt/supabase/.env`).

> **Security TODO:** Rotate `DASHBOARD_PASSWORD`, `POSTGRES_PASSWORD`, `JWT_SECRET`, `ANON_KEY`, and `SERVICE_ROLE_KEY` from Supabase's default placeholders before storing production data.

## Common Operations

```bash
cd /opt/supabase
docker compose ps          # check status
docker compose up -d       # apply .env changes / start
docker compose logs -f     # tail logs
# Note: never run `docker compose down -v` unless you want to wipe data
```
