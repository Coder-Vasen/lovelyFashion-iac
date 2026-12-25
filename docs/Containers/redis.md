# Redis

Shared in-memory cache/queue service running on the `lovely` Docker network.

## Configuration

| Property | Value |
| :--- | :--- |
| **Container Name** | `redis-server` |
| **Image** | `redis:latest` (Redis `8.12.2`) |
| **Network** | `lovely-swarm` *(also attached to legacy `lovely`, `172.18.0.2`)* |
| **Internal Port** | `6379` |
| **Published Host Port** | `32768:6379` *(blocked publicly by `DOCKER-USER`)* |
| **Command** | `redis-server` |
| **Authentication** | None currently configured |

## Persistent Volume

- `volume -> /data`

## Application Connection Details

Any container on the `lovely` network connects using the container name:

```env
REDIS_URL=redis://redis-server:6379
REDIS_HOST=redis-server
REDIS_PORT=6379
```

- **TLS:** Disabled (internal Docker bridge network).
- **Database Index:** `0` (default).

## Hardening Recommendations

- Remove host port mapping `32768:6379` once no external host client needs it.
- Enable `--requirepass` before production traffic uses Redis.
