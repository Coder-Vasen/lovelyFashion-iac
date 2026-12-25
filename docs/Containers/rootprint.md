# Rootprint

Self-hosted logs and OTLP observability platform (API + Postgres + Quickwit).

- **Stack File:** [`docker/portainer/rootprint.yml`](../../docker/portainer/rootprint.yml)
- **Official Docs:** https://docs.rootprint.io/install/docker-compose

## Containers

| Container | Image | Purpose | Healthcheck |
| :--- | :--- | :--- | :--- |
| `rootprint-db` | `postgres:17` | Metadata PostgreSQL database | `pg_isready -U rootprint` |
| `rootprint-quickwit` | `quickwit/quickwit:v0.9.1` | Log/trace search engine | TCP check on `7280` |
| `rootprint` | `ghcr.io/rootprint/rootprint:latest` | Web UI & OTLP API (`8282`) | `GET http://localhost:8282/api/health` |

## Network & Access

- **Network:** `lovely-swarm` (`external: true`)
- **Published Port:** `8282:8282` *(blocked publicly by `DOCKER-USER`)*
- **Cloudflare DNS:** `A` record `rootprint` → `100.80.203.27` (DNS only / grey cloud)
- **NPM Proxy Host:** `rootprint.lovelyfashion.in` → `http://rootprint:8282` (`*.lovelyfashion.in` cert, **Force SSL** ON)
- **Internal OTLP Endpoint (from containers on `lovely`):** `http://rootprint:8282`

## Environment Variables (Portainer Stack)

| Variable | Value / Notes |
| :--- | :--- |
| `ROOTPRINT_ORIGIN` | `https://rootprint.lovelyfashion.in` *(must include `https://`)* |
| `ROOTPRINT_DB_PASSWORD` | Stored in `keys/dev-creds.txt` *(use alphanumeric only to avoid Compose `$` expansion)* |

## Persistent Volumes

- `rootprint-db` → `/var/lib/postgresql/data`
- `rootprint-quickwit` → `/quickwit/qwdata`

## Troubleshooting

- **`ORIGIN is not a valid URL`:** Include the `https://` scheme in `ROOTPRINT_ORIGIN`.
- **`password authentication failed for user "rootprint"`:** Postgres only applies `POSTGRES_PASSWORD` on first volume initialization. Sync with:
  ```bash
  docker exec -i rootprint-db psql -U rootprint -d rootprint <<< "ALTER USER rootprint WITH PASSWORD '<NEW_PASSWORD>';"
  docker restart rootprint
  ```
