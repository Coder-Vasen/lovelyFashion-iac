# Lovely Fashion Suite (Application Swarm Stack)

Main application stack deployed on **Docker Swarm** for zero-downtime rolling updates and built-in load balancing across 2 web replicas.

- **Stack File:** [`docker/portainer/app.yml`](../../docker/portainer/app.yml)
- **Image Registry:** **Oracle Container Registry (OCIR)** — `ap-mumbai-1.ocir.io/${OCI_NAMESPACE}/lovelyfashion-suite:${IMAGE_TAG:-dev}`

## Services

| Service | Replicas | Entrypoint / Command | Port | Update Strategy |
| :--- | :---: | :--- | :---: | :--- |
| `web` | `2` | Default (`bun --bun run start`) | `3000` (internal VIP) | `order: start-first`, `parallelism: 1`, `failure_action: rollback` |
| `worker` | `1` | `bun run worker` *(healthcheck disabled)* | *(none)* | `restart_policy: on-failure` |

## Network & Exposure

- **Network:** `lovely-swarm` (`external: true` attachable overlay)
- **Proxy / Routing:** Point `pos.lovelyfashion.in` → `http://web:3000` in Nginx Proxy Manager (Swarm automatically load-balances across both healthy replicas).
- **Internal Dependencies (on `lovely-swarm`):**
  - Redis: `redis://redis-server:6379`
  - Rootprint OTLP logs: `http://rootprint:8282`
  - Supabase API Gateway: `http://supabase-envoy:8000`

## Health Check (`Dockerfile`)

```dockerfile
HEALTHCHECK --interval=10s --timeout=3s --start-period=15s --retries=3 \
  CMD bun -e "fetch('http://127.0.0.1:3000/').then(r => process.exit(r.ok ? 0 : 1), () => process.exit(1))"
```

`worker` disables this check (`healthcheck: { disable: true }`) because it does not listen on port `3000`.

## Environment Variables

See [`docker/README.MD`](../../docker/README.MD#application-environment-variables-appyml) for the full variable table.

> **Blue-Green Alternative:** Legacy manual blue-green stacks remain in `docker/portainer/app-blue.yml` and `app-green.yml` if ever needed.
