# Docker / Portainer Stacks - Lovely Fashion Suite

Portainer and Docker Compose stacks for `lovelyfashion-contabo-appserver`, unified on the **`lovely-swarm`** attachable overlay network (`691cox1z8czx9f751mzeg4hxd`).

## Stack Files (`portainer/`)

| File | Purpose |
| :--- | :--- |
| [app.yml](portainer/app.yml) | **Active** - Docker Swarm stack for `web` (`replicas: 2`, `order: start-first`, auto-rollback) + `worker` (`replicas: 1`) |
| [app-blue.yml](portainer/app-blue.yml) / [app-green.yml](portainer/app-green.yml) | Optional manual blue-green alternative (superseded by Swarm rolling updates in `app.yml`) |
| [nginx-proxy-manager.yml](portainer/nginx-proxy-manager.yml) | Reverse proxy & wildcard TLS (`*.lovelyfashion.in`) for Tailscale-only admin subdomains |
| [rootprint.yml](portainer/rootprint.yml) | Logs & OTLP observability (`rootprint`, `rootprint-db`, `rootprint-quickwit`) |
| [beszel.yml](portainer/beszel.yml) | Server & Docker monitoring hub + host agent |
| [supabase.yml](portainer/supabase.yml) | Repo copy of `/opt/supabase/docker-compose.yml` (deployed via CLI with `/opt/supabase/volumes/` and `.env`) |

## Registry Setup (Oracle Container Registry - OCIR)

In Portainer → **Registries → Add registry → Custom registry**:
- **Registry URL:** `ap-mumbai-1.ocir.io`
- **Username:** `OCI_USERNAME`
- **Password:** `OCI_AUTH_TOKEN`

## Application Environment Variables (`app.yml`)

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `OCI_NAMESPACE` | Yes | - | Oracle Cloud Object Storage / OCIR namespace |
| `IMAGE_REPO` | No | `ap-mumbai-1.ocir.io/${OCI_NAMESPACE}/lovelyfashion-suite` | Container image repository |
| `IMAGE_TAG` | No | `dev` | Image tag (`dev`, `staging`, `v0.1.0`, `latest`) |
| `DATABASE_URL` | Yes | - | PostgreSQL connection string |
| `STORAGE_ENDPOINT` | Yes | - | S3-compatible storage endpoint |
| `STORAGE_REGION` | Yes | - | Storage bucket region |
| `STORAGE_BUCKET` | Yes | - | Storage bucket name |
| `STORAGE_ACCESSKEY_ID` | Yes | - | Storage access key ID |
| `STORAGE_SECRET_ACCESSKEY` | Yes | - | Storage secret access key |
| `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT` | No | empty | OTLP logs endpoint (`http://rootprint:8282/...`) |
| `POS_OTEL_SERVICE_NAME` | No | `pos-api` | API telemetry service name |
| `POS_WEB_OTEL_SERVICE_NAME` | No | `pos-web` | Browser telemetry service name |
| `POS_WEB_TELEMETRY_ENABLED` | No | `true` | Enable/disable browser telemetry |

## Update & Rollback

Update `IMAGE_TAG` in Portainer → **Stacks → app** and click **Update the stack** (with **Re-pull image and redeploy**). Swarm starts the new replica, waits for `HEALTHCHECK`, shifts traffic, and stops the old replica - automatically rolling back if health checks fail.

> **Migrations:** Run `bun run db:migrate` from CI or a host machine before deploying schema changes (`drizzle-kit` is excluded from the slim runtime image).
