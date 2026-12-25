# Beszel (Server & Container Monitoring)

Lightweight server and Docker monitoring hub (`beszel`) and host agent (`beszel-agent`) deployed in a single Portainer stack.

- **Stack File:** [`docker/portainer/beszel.yml`](../../docker/portainer/beszel.yml)
- **Official Repo:** https://github.com/henrygd/beszel

## Services

| Service | Container | Image | Network | Port |
| :--- | :--- | :--- | :--- | :---: |
| `beszel` | `beszel` | `henrygd/beszel:latest` | `lovely-swarm` (`external: true`) | `8090:8090` |
| `beszel-agent` | `beszel-agent` | `henrygd/beszel-agent:latest` | `host` | `45876` |

## First-Time Setup

1. Deploy `docker/portainer/beszel.yml` in Portainer.
2. Add Cloudflare DNS `A` record: `beszel` → `100.80.203.27` (**DNS only / grey cloud**).
3. Add Proxy Host in Nginx Proxy Manager:
   - Domain: `beszel.lovelyfashion.in`
   - Forward: `http://beszel:8090`
   - SSL: `*.lovelyfashion.in`, **Force SSL** ON, **Websockets** ON.
4. Open `https://beszel.lovelyfashion.in` and create your admin account.
5. Click **Add System**:
   - Host / IP: `100.80.203.27` *(or Docker gateway `172.18.0.1`)*
   - Port: `45876`
   - Copy the generated **Public Key**.
6. In Portainer → **Stacks → beszel**, set `BESZEL_KEY=<copied-public-key>` and click **Update the stack**.

## Persistent Volume

- `beszel-data` → `/beszel_data` (PocketBase DB, users, metrics history, alert rules)
