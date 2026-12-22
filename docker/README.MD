# Docker / Portainer Stack - Lovely Fashion Suite

Single Portainer stack (`portainer/portainer.yml`) for deploying **Lovely Fashion Suite** from GitHub Container Registry (GHCR).

Currently includes **application services only**:
- `web` (`lfs-web`) - Next.js 16 + Hono API server on port `3000`
- `worker` (`lfs-worker`) - Invoice PDF & monthly export worker (same image, `--entrypoint bun run worker`)

> Redis and PostgreSQL will be added to this same stack and `lfs-net` network in a future update.

## Deploy in Portainer

1. **Add GHCR registry (if package is private):**
   - **Registries → Add registry → Custom registry**
   - Registry URL: `ghcr.io`
   - Username: GitHub username
   - Password: GitHub PAT with `read:packages` scope
2. **Create Stack:**
   - **Stacks → Add stack**
   - Name: `lovely-fashion-suite`
   - Upload or paste `portainer/portainer.yml`
   - Add the environment variables below in **Environment variables**
   - Click **Deploy the stack**

## Environment Variables

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `IMAGE_TAG` | No | `dev` | GHCR tag (`dev`, `staging`, `v0.1.0`, `latest`) |
| `APP_PORT` | No | `3000` | Host port mapped to container port `3000` |
| `DATABASE_URL` | Yes | - | PostgreSQL connection string |
| `STORAGE_ENDPOINT` | Yes | - | S3-compatible storage endpoint |
| `STORAGE_REGION` | Yes | - | Storage bucket region |
| `STORAGE_BUCKET` | Yes | - | Storage bucket name |
| `STORAGE_ACCESSKEY_ID` | Yes | - | Storage access key ID |
| `STORAGE_SECRET_ACCESSKEY` | Yes | - | Storage secret access key |
| `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT` | No | empty | OTLP logs endpoint |
| `POS_OTEL_SERVICE_NAME` | No | `pos-api` | API telemetry service name |
| `POS_WEB_OTEL_SERVICE_NAME` | No | `pos-web` | Browser telemetry service name |
| `POS_WEB_TELEMETRY_ENABLED` | No | `true` | Enable/disable browser telemetry |

## Update / Rollback

Change `IMAGE_TAG` in the Portainer stack environment variables (e.g. `v0.2.0` → `v0.1.0`) and click **Update the stack** with **Re-pull image and redeploy** enabled.

> **Migrations:** Run `bun run db:migrate` from CI or a host machine before deploying a version with schema changes (`drizzle-kit` is not included in the slim runtime image).
