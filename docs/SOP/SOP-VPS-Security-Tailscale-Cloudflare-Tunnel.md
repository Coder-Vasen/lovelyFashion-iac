# SOP: VPS Hardening with Tailscale, Cloudflare Tunnel & UFW

**Server:** `lovelyfashion-contabo-appserver` (`13.140.68.206`, Ubuntu 24.04 LTS)
**Tailscale IP:** `100.80.203.27` (`tailscale0`)
**Goal:** Allow **only port `22/tcp`** on the public IP. Route all private/admin access (SSH, Portainer, Redis) over **Tailscale** and all public web traffic over **Cloudflare Tunnel (`cloudflared`)**.

---

## Current Baseline

- **Tailscale:** Installed & active (`100.80.203.27`).
- **UFW:** Active (`default deny incoming`), currently allows `22`, `80`, `443`, `9443` from anywhere.
- **Docker containers:** `portainer` (`8000`, `9443`), `redis-server` (`32768 -> 6379`).
- **Cloudflare Tunnel:** Not installed yet.

> **Important:** Docker bypasses UFW's `INPUT` chain via `iptables`. Removing `9443` from UFW alone will **not** block Docker-published ports (`8000`, `9443`, `32768`) from the public internet. You must either bind them to `127.0.0.1` / `100.80.203.27` or drop public ingress in `DOCKER-USER` (Step 4).

---

## Step 1: Allow Tailscale & Verify Access

```bash
# Allow all inbound traffic from the Tailscale interface
sudo ufw allow in on tailscale0

# Confirm SSH still works over Tailscale before removing any rules
# From your workstation (with Tailscale connected):
ssh deploy@100.80.203.27
```

---

## Step 2: Restrict Public Inbound to Port 22 Only

```bash
# Remove public rules for HTTP, HTTPS, and Portainer
sudo ufw delete allow 80/tcp
sudo ufw delete allow 443/tcp
sudo ufw delete allow 9443/tcp

# Confirm only 22/tcp (public) and tailscale0 remain
sudo ufw status numbered
```

Expected rules:

- `22/tcp` — `ALLOW IN` from `Anywhere` (IPv4 & IPv6)
- `Anywhere on tailscale0` — `ALLOW IN` from `Anywhere`
- Default policy: `deny (incoming)`, `allow (outgoing)`

---

## Step 3: Set Up Cloudflare Tunnel (`cloudflared`)

1. Open **Cloudflare Zero Trust → Networks → Tunnels → Create a tunnel**.
2. Choose **Cloudflared**, name it (e.g. `lovelyfashion-appserver`), and copy the install/run token.
3. **Option A — Install on host (Debian/Ubuntu 64-bit):**
   ```bash
   curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
   echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared noble main' | sudo tee /etc/apt/sources.list.d/cloudflared.list
   sudo apt-get update && sudo apt-get install -y cloudflared
   sudo cloudflared service install <TUNNEL_TOKEN>
   sudo systemctl status cloudflared
   ```
4. **Option B — Run in `portainer.yml` stack:** add a `cloudflared` service on `lfs-net` with `command: tunnel --no-autoupdate run --token ${CLOUDFLARE_TUNNEL_TOKEN}` pointing directly to `http://web:3000`.
5. In the tunnel's **Public Hostname** tab, add a route:
   - **Hostname:** `app.<your-domain>` (or root domain)
   - **Service:** `http://localhost:3000` (Option A) or `http://web:3000` (Option B)

---

## Step 4: Block Public Access to Docker-Published Ports

Docker publishes container ports directly through `iptables`, bypassing UFW. Add a `DOCKER-USER` rule that drops inbound traffic from the public interface (`eth0`) to container ports while allowing `tailscale0` and established connections:

```bash
# Persist via /etc/ufw/after.rules (add before COMMIT)
sudo iptables -I DOCKER-USER -i eth0 -m conntrack --ctstate ESTABLISHED,RELATED -j RETURN
sudo iptables -A DOCKER-USER -i eth0 -j DROP
```

> **Alternative (preferred per-service):** Bind private containers explicitly to loopback or Tailscale IP:
>
> - `127.0.0.1:3000:3000` for `web` (when `cloudflared` runs on host)
> - `100.80.203.27:9443:9443` for `portainer`
> - Do not publish Redis (`6379`) to the host; let containers talk over `lfs-net`.

---

## Step 5: Verification Checklist

- [ ] **Public SSH works:** `ssh deploy@13.140.68.206` succeeds.
- [ ] **Tailscale SSH works:** `ssh deploy@100.80.203.27` succeeds.
- [ ] **Portainer blocked publicly:** `https://13.140.68.206:9443` times out.
- [ ] **Portainer works over Tailscale:** `https://100.80.203.27:9443` loads.
- [ ] **Redis blocked publicly:** `13.140.68.206:32768` times out.
- [ ] **App reachable via Cloudflare Tunnel:** `https://app.<your-domain>` returns HTTP `200`.
- [ ] **App port blocked publicly:** `http://13.140.68.206:3000` times out.

---

## Rollback

```bash
# Re-enable public Portainer access if needed in an emergency
sudo ufw allow 9443/tcp
sudo iptables -D DOCKER-USER -i eth0 -j DROP
```
