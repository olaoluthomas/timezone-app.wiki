# Timezone App — Container Deployment Guide

Deploy the timezone app on a VM using **Podman** (rootless) or **Docker**, with automated registry-based updates.

**Image**: `ghcr.io/olaoluthomas/timezone-app`
**Platforms**: linux/amd64, linux/arm64
**Port**: 3000
**Health**: `GET /health` (liveness), `GET /health/ready` (readiness)

---

## 1. Prerequisites

**Container runtime** — install one of:
- **Podman** (rootless preferred) — also run `loginctl enable-linger $USER`
- **Docker Engine** — also run `sudo usermod -aG docker $USER` and re-login

**Network access** to `ghcr.io` and `api.ipapi.co`.

---

## 2. Pull and Run

### Podman

```bash
podman pull ghcr.io/olaoluthomas/timezone-app:latest

podman run -d \
  --name timezone-app \
  -p 3000:3000 \
  -e NODE_ENV=production \
  -e LOG_LEVEL=info \
  --stop-timeout=30 \
  --label io.containers.autoupdate=registry \
  ghcr.io/olaoluthomas/timezone-app:latest
```

### Docker

```bash
docker pull ghcr.io/olaoluthomas/timezone-app:latest

docker run -d \
  --name timezone-app \
  -p 3000:3000 \
  -e NODE_ENV=production \
  -e LOG_LEVEL=info \
  --stop-timeout 30 \
  --restart unless-stopped \
  ghcr.io/olaoluthomas/timezone-app:latest
```

**Optional env vars**: `PORT` (default 3000), `ALLOWED_ORIGINS`, `CACHE_TTL` (default 86400s), `RATE_LIMIT_API` (default 100 req/15min).

---

## 3. Verify

Substitute `podman` or `docker` throughout:

```bash
podman ps
podman healthcheck run timezone-app
curl -s http://localhost:3000/health | python3 -m json.tool
curl -s http://localhost:3000/health/ready | python3 -m json.tool
curl -s http://localhost:3000/api/timezone | python3 -m json.tool
```

All endpoints should return HTTP 200 with JSON.

---

## 4. Service Management

### Podman: Systemd (Rootless)

```bash
mkdir -p ~/.config/systemd/user
podman generate systemd --new --name timezone-app \
  > ~/.config/systemd/user/container-timezone-app.service
systemctl --user daemon-reload
systemctl --user enable --now container-timezone-app.service

# Hand ownership to systemd
podman stop timezone-app && podman rm timezone-app
systemctl --user start container-timezone-app.service
```

> `--new` makes systemd run `podman run` (not `podman start`) on each start — required for auto-updates.

### Docker

Already handled by `--restart unless-stopped` in the run command. Ensure the daemon starts on boot:

```bash
sudo systemctl enable docker
```

---

## 5. Automated Updates

### Podman: Auto-Update

Requires the `autoupdate` label (Section 2) and a systemd unit with `--new` (Section 4).

```bash
systemctl --user enable --now podman-auto-update.timer   # checks daily
```

To customize frequency, override the timer's `OnCalendar` via `systemctl --user edit podman-auto-update.timer`.

Test: `podman auto-update --dry-run`

### Docker: Watchtower

[Watchtower](https://containrrr.dev/watchtower/) monitors and redeploys when a new image is available.

```bash
docker run -d \
  --name watchtower \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower \
  --interval 21600 --cleanup \
  timezone-app
```

Checks every 6 hours. Test: `docker run --rm -v /var/run/docker.sock:/var/run/docker.sock containrrr/watchtower --run-once timezone-app`

---

## 6. Monitoring and Logs

```bash
podman logs -f timezone-app
podman inspect --format='{{.State.Health.Status}}' timezone-app

# Podman + systemd only:
journalctl --user -u container-timezone-app.service -f
```

---

## 7. Updating Manually

**Podman (with systemd):**
```bash
podman pull ghcr.io/olaoluthomas/timezone-app:latest
systemctl --user restart container-timezone-app.service
```

**Docker (or Podman without systemd):**
```bash
docker pull ghcr.io/olaoluthomas/timezone-app:latest
docker stop timezone-app && docker rm timezone-app
# Re-run the command from Section 2
```

---

## 8. Rollback

Pin to a specific version tag instead of `latest`. Available tags: `1.4.1` (exact), `1.4` (latest patch), `1` (latest minor), `sha-<commit>`.

**Podman (with systemd):**
```bash
systemctl --user stop container-timezone-app.service
sed -i 's|timezone-app:latest|timezone-app:1.4.1|' \
  ~/.config/systemd/user/container-timezone-app.service
systemctl --user daemon-reload
systemctl --user start container-timezone-app.service
```

**Docker:** Stop, remove, and re-run Section 2 with `ghcr.io/olaoluthomas/timezone-app:1.4.1`.

---

## 9. Production Hardening

> **Production Extras** — adopt incrementally. All commands work with both `podman` and `docker`.

### 9a. TLS with Caddy Reverse Proxy

Caddy provides automatic HTTPS via Let's Encrypt. Create a shared network, re-create the app without `-p` (Caddy handles external traffic), and run Caddy with a `Caddyfile`:

```bash
podman network create timezone-net

podman run -d --name timezone-app --network timezone-net \
  -e NODE_ENV=production -e LOG_LEVEL=info --stop-timeout=30 \
  ghcr.io/olaoluthomas/timezone-app:latest

# ~/caddy/Caddyfile: your-domain.com { reverse_proxy timezone-app:3000 }

podman run -d --name caddy --network timezone-net \
  -p 80:80 -p 443:443 \
  -v ~/caddy/Caddyfile:/etc/caddy/Caddyfile:ro \
  -v caddy-data:/data -v caddy-config:/config \
  docker.io/library/caddy:2-alpine
```

> DNS must point to the VM's public IP.

### 9b. Firewall Rules

Allow 80/443 only. Block direct access to 3000.

```bash
# firewalld
sudo firewall-cmd --permanent --add-service={http,https} && sudo firewall-cmd --reload

# or ufw
sudo ufw allow 80,443/tcp && sudo ufw deny 3000/tcp
```

### 9c. Log Rotation

Add to your run command: `--log-opt max-size=10m --log-opt max-file=3`

### 9d. Resource Limits

Add to your run command: `--memory=256m --cpus=0.5`

### 9e. Backup and Disaster Recovery

The app is fully stateless. Recovery = re-pull image + re-apply systemd unit/Caddyfile.

### 9f. Monitoring and Alerting

Simple cron health check:

```bash
*/5 * * * * curl -sf http://localhost:3000/health/ready > /dev/null || echo "timezone-app DOWN" | mail -s "ALERT" your-email@example.com
```

### 9g. Security Hardening

Add to your run command:

```bash
--read-only \
--cap-drop=ALL \
--security-opt=no-new-privileges \
--tmpfs /tmp:rw,noexec,nosuid,size=64m \
--tmpfs /app/logs:rw,noexec,nosuid,size=128m
```

The `tmpfs` mounts provide writable scratch space for Node.js (`/tmp`) and Winston logs (`/app/logs`) while keeping the root filesystem read-only.

---

## Complete Production Run Commands

### Podman

```bash
podman run -d \
  --name timezone-app \
  --network timezone-net \
  -e NODE_ENV=production \
  -e LOG_LEVEL=info \
  --stop-timeout=30 \
  --label io.containers.autoupdate=registry \
  --memory=256m --cpus=0.5 \
  --read-only --cap-drop=ALL --security-opt=no-new-privileges \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --tmpfs /app/logs:rw,noexec,nosuid,size=128m \
  --log-opt max-size=10m --log-opt max-file=3 \
  ghcr.io/olaoluthomas/timezone-app:latest
```

Then: `podman generate systemd --new` (Section 4) + `podman-auto-update.timer` (Section 5).

### Docker

```bash
docker run -d \
  --name timezone-app \
  --network timezone-net \
  -e NODE_ENV=production \
  -e LOG_LEVEL=info \
  --stop-timeout 30 \
  --restart unless-stopped \
  --memory=256m --cpus=0.5 \
  --read-only --cap-drop=ALL --security-opt=no-new-privileges \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --tmpfs /app/logs:rw,noexec,nosuid,size=128m \
  --log-opt max-size=10m --log-opt max-file=3 \
  ghcr.io/olaoluthomas/timezone-app:latest
```

Then: set up Watchtower (Section 5).

---

## Appendix A: Compose Deployment

The repo includes a `docker-compose.yml` compatible with `docker compose` and `podman-compose`. It encodes all production hardening from Section 9 declaratively.

### Deploy

```bash
git clone https://github.com/olaoluthomas/timezone-app.git
cd timezone-app

# Pull from GHCR and start
docker compose pull timezone-app && docker compose up -d timezone-app

# Or build locally
docker compose up -d --build timezone-app
```

Services: **`timezone-app`** (production, starts by default) and **`timezone-app-dev`** (dev profile: `docker compose --profile dev up timezone-app-dev`).

### Update

```bash
docker compose pull timezone-app && docker compose up -d timezone-app
```

Use compose for local dev and simple deployments. Use manual run + systemd/Watchtower for production with native auto-updates.
