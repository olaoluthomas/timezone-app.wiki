# Timezone App — Container Deployment Guide

Deploy the timezone app as a container on a VM using **Podman** (rootless) or **Docker**, with automated registry-based updates.

**Image**: `ghcr.io/olaoluthomas/timezone-app`
**Platforms**: linux/amd64, linux/arm64
**Port**: 3000
**Health**: `GET /health` (liveness), `GET /health/ready` (readiness)

---

## 1. Prerequisites

**Container runtime** — install one of:
- **Podman** (rootless preferred): `podman --version`
- **Docker Engine**: `docker --version`

**For Podman** — enable systemd user linger so services survive logout:
```bash
loginctl enable-linger $USER
```

**For Docker** — ensure your user is in the `docker` group (or use rootless Docker):
```bash
sudo usermod -aG docker $USER
# Log out and back in for the group change to take effect
```

**Network access** to:
- `ghcr.io` (container registry)
- `api.ipapi.co` (geolocation API used at runtime)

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

> **Differences**: Podman uses `--label io.containers.autoupdate=registry` for native auto-updates (see Section 5). Docker uses `--restart unless-stopped` for automatic restart on crash/reboot (Podman handles this via systemd instead).

**Flags explained:**

| Flag | Purpose |
|------|---------|
| `-d` | Run detached (background) |
| `--name timezone-app` | Container name for management commands |
| `-p 3000:3000` | Map host port 3000 to container port 3000 |
| `-e NODE_ENV=production` | Production mode (security headers, no debug) |
| `-e LOG_LEVEL=info` | Logging verbosity (`debug`, `info`, `warn`, `error`) |
| `--stop-timeout 30` | Wait 30s for graceful shutdown (matches app's SIGTERM handler) |

**Optional environment variables:**

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3000` | Server listen port |
| `ALLOWED_ORIGINS` | *(empty)* | CORS whitelist (comma-separated domains) |
| `CACHE_TTL` | `86400` | Geolocation cache TTL in seconds (24h) |
| `RATE_LIMIT_API` | `100` | API requests per 15-minute window |

---

## 3. Verify

Commands are the same for both runtimes — substitute `podman` or `docker`:

```bash
# Check container is running and healthy
podman ps                              # or: docker ps
podman healthcheck run timezone-app    # or: docker inspect --format='{{.State.Health.Status}}' timezone-app

# Test endpoints
curl -s http://localhost:3000/health | python3 -m json.tool
curl -s http://localhost:3000/health/ready | python3 -m json.tool
curl -s http://localhost:3000/api/timezone | python3 -m json.tool
```

Expected: all return HTTP 200 with JSON responses. The `/health/ready` endpoint checks that the geolocation API is reachable.

---

## 4. Service Management

### Podman: Systemd Integration (Rootless)

Running the container under systemd gives you auto-restart on crash, boot-time startup, and journal logging.

```bash
# Create the systemd user directory if it doesn't exist
mkdir -p ~/.config/systemd/user

# Generate a systemd unit from the running container
podman generate systemd --new --name timezone-app \
  > ~/.config/systemd/user/container-timezone-app.service

# Reload systemd and enable the service
systemctl --user daemon-reload
systemctl --user enable --now container-timezone-app.service

# Stop managing the container directly — systemd owns it now
podman stop timezone-app
podman rm timezone-app

# Systemd will recreate it via the unit file
systemctl --user start container-timezone-app.service
```

Verify systemd is managing it:

```bash
systemctl --user status container-timezone-app.service
```

> **Note**: The `--new` flag in `podman generate systemd` means systemd will `podman run` a fresh container each time the service starts (rather than `podman start` an existing one). This is important for auto-updates to work — systemd pulls the latest image on each restart.

### Docker: Restart Policy

Docker handles auto-restart natively via the `--restart` flag (already included in the run command above):

```bash
# The container restarts automatically on crash or reboot
docker run -d --restart unless-stopped ...

# To check restart policy
docker inspect --format='{{.HostConfig.RestartPolicy.Name}}' timezone-app

# To update an existing container's restart policy
docker update --restart unless-stopped timezone-app
```

For boot-time startup, ensure the Docker daemon is enabled:

```bash
sudo systemctl enable docker
```

---

## 5. Automated Updates

### Podman: Auto-Update (Recommended)

Podman has a built-in auto-update mechanism. It checks the registry for a newer image digest matching the tag, and if found, restarts the container with the new image.

**Requirements** (already satisfied if you followed Section 2 + 4):
1. Container was run with `--label io.containers.autoupdate=registry`
2. Container is managed by a systemd unit created with `podman generate systemd --new`

**Enable the auto-update timer:**

```bash
systemctl --user enable --now podman-auto-update.timer
```

This checks for updates daily by default. To check the schedule:

```bash
systemctl --user list-timers podman-auto-update.timer
```

**To customize the interval** (e.g., check every 6 hours):

```bash
mkdir -p ~/.config/systemd/user/podman-auto-update.timer.d

cat > ~/.config/systemd/user/podman-auto-update.timer.d/override.conf << 'EOF'
[Timer]
OnCalendar=
OnCalendar=*-*-* 00/6:00:00
EOF

systemctl --user daemon-reload
```

**Test it manually:**

```bash
podman auto-update --dry-run    # Check what would be updated
podman auto-update              # Actually update
```

### Docker: Watchtower

[Watchtower](https://containrrr.dev/watchtower/) monitors running containers and automatically pulls and redeploys when a new image is available.

```bash
docker run -d \
  --name watchtower \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower \
  --interval 21600 \
  --cleanup \
  timezone-app
```

| Flag | Purpose |
|------|---------|
| `-v /var/run/docker.sock` | Watchtower needs access to the Docker socket to manage containers |
| `--interval 21600` | Check for updates every 6 hours (in seconds) |
| `--cleanup` | Remove old images after updating |
| `timezone-app` | Only watch this specific container (omit to watch all) |

**Test it manually:**

```bash
docker run --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower \
  --run-once \
  timezone-app
```

### Either Runtime: Custom Script

If you prefer more control, use a script triggered by a systemd timer or cron job. Replace `podman` with `docker` as needed:

```bash
#!/usr/bin/env bash
# ~/bin/update-timezone-app.sh

set -euo pipefail

RUNTIME="${1:-podman}"  # Pass "docker" or "podman" as first argument
IMAGE="ghcr.io/olaoluthomas/timezone-app:latest"

# Get current digest
CURRENT=$($RUNTIME inspect --format='{{.Image}}' timezone-app 2>/dev/null || echo "none")

# Pull latest
$RUNTIME pull "$IMAGE"

# Get new digest
NEW=$($RUNTIME inspect --format='{{.Id}}' "$IMAGE")

if [ "$CURRENT" != "$NEW" ]; then
    echo "$(date): New image detected, restarting..."
    $RUNTIME stop timezone-app
    $RUNTIME rm timezone-app
    # Re-run with your production flags (or use systemctl restart for Podman)
    echo "$(date): Updated to $NEW — recreate the container with your run command"
else
    echo "$(date): Image unchanged"
fi
```

```bash
chmod +x ~/bin/update-timezone-app.sh

# Add to crontab (every 6 hours)
(crontab -l 2>/dev/null; echo "0 */6 * * * $HOME/bin/update-timezone-app.sh podman >> $HOME/logs/timezone-update.log 2>&1") | crontab -
```

---

## 6. Monitoring and Logs

Substitute `podman` or `docker` as appropriate:

```bash
# Live logs
podman logs -f timezone-app          # or: docker logs -f timezone-app

# Via journald (Podman + systemd only)
journalctl --user -u container-timezone-app.service -f

# Health check status
podman inspect --format='{{.State.Health.Status}}' timezone-app
# or: docker inspect --format='{{.State.Health.Status}}' timezone-app
# Returns: healthy | unhealthy | starting

# Recent health check results
podman inspect --format='{{json .State.Health}}' timezone-app | python3 -m json.tool
# or: docker inspect --format='{{json .State.Health}}' timezone-app | python3 -m json.tool
```

---

## 7. Updating Manually

If you need to update outside the automated cycle:

### Podman (with systemd)

```bash
podman pull ghcr.io/olaoluthomas/timezone-app:latest
systemctl --user restart container-timezone-app.service
```

### Podman (without systemd) or Docker

```bash
podman pull ghcr.io/olaoluthomas/timezone-app:latest    # or: docker pull ...
podman stop timezone-app && podman rm timezone-app        # or: docker stop ... && docker rm ...
# Re-run the run command from Section 2
```

---

## 8. Rollback

Pin to a specific version tag instead of `latest`:

### Podman (with systemd)

```bash
systemctl --user stop container-timezone-app.service

# Edit the systemd unit to use a specific tag
sed -i 's|timezone-app:latest|timezone-app:1.4.1|' \
  ~/.config/systemd/user/container-timezone-app.service

systemctl --user daemon-reload
systemctl --user start container-timezone-app.service
```

### Docker

```bash
docker stop timezone-app && docker rm timezone-app
docker run -d \
  --name timezone-app \
  -p 3000:3000 \
  -e NODE_ENV=production \
  -e LOG_LEVEL=info \
  --stop-timeout 30 \
  --restart unless-stopped \
  ghcr.io/olaoluthomas/timezone-app:1.4.1
```

Available tags follow semver: `1.4.1` (exact), `1.4` (latest patch), `1` (latest minor+patch), `sha-<commit>` (exact commit).

---

## 9. Production Hardening

> The sections below are marked **Production Extra** — they go beyond basic deployment and address concerns for a mature, public-facing service. Each is independent; adopt them incrementally as needed.
>
> All commands in this section work with both `podman` and `docker` unless noted otherwise.

### 9a. TLS with Caddy Reverse Proxy — *Production Extra*

Caddy provides automatic HTTPS with Let's Encrypt. Run it alongside the timezone app using a shared container network.

```bash
# Create a shared network
podman network create timezone-net    # or: docker network create timezone-net

# Re-create the timezone app on this network (no -p flag — Caddy handles external traffic)
podman run -d \
  --name timezone-app \
  --network timezone-net \
  -e NODE_ENV=production \
  -e LOG_LEVEL=info \
  --stop-timeout=30 \
  ghcr.io/olaoluthomas/timezone-app:latest
```

Create a Caddyfile:

```bash
mkdir -p ~/caddy

cat > ~/caddy/Caddyfile << 'EOF'
your-domain.com {
    reverse_proxy timezone-app:3000
}
EOF
```

Run Caddy:

```bash
podman run -d \
  --name caddy \
  --network timezone-net \
  -p 80:80 \
  -p 443:443 \
  -v ~/caddy/Caddyfile:/etc/caddy/Caddyfile:ro \
  -v caddy-data:/data \
  -v caddy-config:/config \
  docker.io/library/caddy:2-alpine
```

Caddy will:
- Obtain a Let's Encrypt TLS certificate automatically
- Renew the certificate before expiry
- Redirect HTTP to HTTPS
- Proxy all traffic to the timezone app on port 3000

> Replace `your-domain.com` with your actual domain. DNS must point to the VM's public IP.

**Alternative**: nginx + certbot. More manual setup for cert provisioning and renewal.

### 9b. Firewall Rules — *Production Extra*

Only expose ports 80 and 443 (via the reverse proxy). Block direct access to port 3000.

```bash
# firewalld (RHEL/Fedora/CentOS)
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --remove-port=3000/tcp  # if previously opened
sudo firewall-cmd --reload

# Or ufw (Ubuntu/Debian)
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw deny 3000/tcp
sudo ufw enable
```

### 9c. Log Rotation — *Production Extra*

Container logs can grow unbounded. Limit them:

```bash
# Option 1: Set log limits on the container (add to your run command)
--log-opt max-size=10m --log-opt max-file=3

# Option 2: Docker daemon-level default (Docker only)
# Add to /etc/docker/daemon.json:
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
# Then restart: sudo systemctl restart docker

# Option 3: If using systemd/journald (Podman), configure journal limits
sudo mkdir -p /etc/systemd/journald.conf.d
sudo cat > /etc/systemd/journald.conf.d/size.conf << 'EOF'
[Journal]
SystemMaxUse=500M
EOF
sudo systemctl restart systemd-journald
```

### 9d. Resource Limits — *Production Extra*

Prevent the container from consuming the entire VM:

```bash
# Add to your run command (works with both podman and docker):
--memory=256m --cpus=0.5
```

The timezone app is lightweight — 256MB RAM and half a CPU core is generous. Adjust based on observed usage (`podman stats timezone-app` or `docker stats timezone-app`).

### 9e. Backup and Disaster Recovery — *Production Extra*

The timezone app is **fully stateless** — there is no data to back up. Recovery is:

1. Re-pull the image: `podman pull ghcr.io/olaoluthomas/timezone-app:latest` (or `docker pull`)
2. Re-apply the systemd unit file (Podman) or re-run with `--restart unless-stopped` (Docker)
3. Re-apply the Caddyfile (if using TLS)

**Keep these files in version control or a config management tool:**
- `~/.config/systemd/user/container-timezone-app.service` (Podman)
- `~/caddy/Caddyfile`
- `~/bin/update-timezone-app.sh` (if using custom update script)

### 9f. Monitoring and Alerting — *Production Extra*

**Simple approach** — cron job that checks health and alerts on failure:

```bash
cat > ~/bin/check-timezone-health.sh << 'SCRIPT'
#!/usr/bin/env bash
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/health/ready)
if [ "$HTTP_CODE" != "200" ]; then
    echo "$(date): timezone-app health check FAILED (HTTP $HTTP_CODE)" | \
      mail -s "ALERT: timezone-app unhealthy" your-email@example.com
fi
SCRIPT

chmod +x ~/bin/check-timezone-health.sh

# Check every 5 minutes
(crontab -l 2>/dev/null; echo "*/5 * * * * $HOME/bin/check-timezone-health.sh") | crontab -
```

**Advanced approach** — if you run Prometheus + Grafana on the VM or cluster:
- Add Prometheus annotations to scrape `/health`
- Use cAdvisor or Podman's `--metrics` for container-level metrics
- Set up Grafana alerts for unhealthy status or high response latency

### 9g. Security Hardening — *Production Extra*

Add these flags to your run command for defense in depth (works with both `podman` and `docker`):

```bash
--read-only \
--cap-drop=ALL \
--security-opt=no-new-privileges \
--tmpfs /tmp:rw,noexec,nosuid,size=64m \
--tmpfs /app/logs:rw,noexec,nosuid,size=128m
```

| Flag | Purpose |
|------|---------|
| `--read-only` | Container filesystem is read-only (app doesn't write to disk) |
| `--cap-drop=ALL` | Drop all Linux capabilities (app doesn't need any) |
| `--security-opt=no-new-privileges` | Prevent privilege escalation via setuid/setgid |
| `--tmpfs /tmp` | Writable tmpfs for any temp file needs (Node.js may need `/tmp`) |
| `--tmpfs /app/logs` | Writable tmpfs for Winston log files |

Combined with rootless Podman (or rootless Docker), this provides strong isolation with no root access at any level.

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
  --memory=256m \
  --cpus=0.5 \
  --read-only \
  --cap-drop=ALL \
  --security-opt=no-new-privileges \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --tmpfs /app/logs:rw,noexec,nosuid,size=128m \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  ghcr.io/olaoluthomas/timezone-app:latest
```

Then generate the systemd unit and enable auto-updates as described in Sections 4 and 5.

### Docker

```bash
docker run -d \
  --name timezone-app \
  --network timezone-net \
  -e NODE_ENV=production \
  -e LOG_LEVEL=info \
  --stop-timeout 30 \
  --restart unless-stopped \
  --memory=256m \
  --cpus=0.5 \
  --read-only \
  --cap-drop=ALL \
  --security-opt=no-new-privileges \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --tmpfs /app/logs:rw,noexec,nosuid,size=128m \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  ghcr.io/olaoluthomas/timezone-app:latest
```

Then set up Watchtower for automated updates as described in Section 5.

---

## Appendix A: Compose Deployment

The repository includes a `docker-compose.yml` that works with `docker compose`, `podman-compose`, and `podman compose`. This is an alternative to the manual run commands above — the compose file encodes all the same production hardening (read-only filesystem, dropped capabilities, resource limits, tmpfs mounts) declaratively.

### Prerequisites

Install one of:
- **docker compose** (V2): included with Docker Desktop or `docker-compose-plugin`
- **podman-compose**: `pip install podman-compose` (or via your package manager)

### Clone and Deploy

```bash
git clone https://github.com/olaoluthomas/timezone-app.git
cd timezone-app
```

**Pull the pre-built image from GHCR** (no local build needed):

```bash
docker compose pull timezone-app          # or: podman-compose pull timezone-app
docker compose up -d timezone-app         # or: podman-compose up -d timezone-app
```

**Or build locally** from the Dockerfile:

```bash
docker compose up -d --build timezone-app   # or: podman-compose up -d --build timezone-app
```

> When both `image` and `build` are present in the compose file, `pull` fetches from GHCR while `--build` builds locally and tags the result.

### Verify

```bash
docker compose ps                                                  # or: podman-compose ps
curl -s http://localhost:3000/health | python3 -m json.tool
curl -s http://localhost:3000/health/ready | python3 -m json.tool
curl -s http://localhost:3000/api/timezone | python3 -m json.tool
```

### What the Compose File Provides

The `docker-compose.yml` defines two services:

**`timezone-app`** — production service (starts by default):

| Setting | Value | Purpose |
|---------|-------|---------|
| `image` | `ghcr.io/olaoluthomas/timezone-app:latest` | Pull from GHCR |
| `NODE_ENV` | `production` | Production mode (JSON logs, security headers) |
| `LOG_LEVEL` | `info` | Standard log verbosity |
| `stop_grace_period` | `30s` | Matches app's SIGTERM graceful shutdown timeout |
| `read_only` | `true` | Read-only root filesystem |
| `cap_drop` | `ALL` | Drop all Linux capabilities |
| `security_opt` | `no-new-privileges` | Prevent privilege escalation |
| `tmpfs` | `/tmp` (64m), `/app/logs` (128m) | Writable scratch space for Node.js and Winston logs |
| `mem_limit` | `256m` | Memory ceiling |
| `cpus` | `0.5` | CPU ceiling |
| `healthcheck` | `GET /health` every 30s | Built-in container health monitoring |

**`timezone-app-dev`** — development service (opt-in via profile):

| Setting | Value | Purpose |
|---------|-------|---------|
| `target` | `builder` | Uses Dockerfile builder stage (includes dev dependencies) |
| `NODE_ENV` | `development` | Debug mode |
| `LOG_LEVEL` | `debug` | Verbose logging |
| `volumes` | `./src`, `./tests` (read-only) | Live source mounts for hot-reload |
| `command` | `npx nodemon src/index.js` | Auto-restart on file changes |
| `port` | `3001` | Avoids conflict with production service |
| `profiles` | `dev` | Only starts when explicitly requested |

Start the dev service:

```bash
docker compose --profile dev up timezone-app-dev     # or: podman-compose --profile dev up timezone-app-dev
```

### Updating

```bash
docker compose pull timezone-app          # or: podman-compose pull timezone-app
docker compose up -d timezone-app         # or: podman-compose up -d timezone-app
```

This pulls the latest image from GHCR and recreates the container. For automated updates with compose, set up a cron job:

```bash
# Docker
(crontab -l 2>/dev/null; echo "0 */6 * * * cd /path/to/timezone-app && docker compose pull timezone-app && docker compose up -d timezone-app >> ~/logs/timezone-update.log 2>&1") | crontab -

# Podman
(crontab -l 2>/dev/null; echo "0 */6 * * * cd /path/to/timezone-app && podman-compose pull timezone-app && podman-compose up -d timezone-app >> ~/logs/timezone-update.log 2>&1") | crontab -
```

### Stopping and Removing

```bash
# Stop the service
docker compose down                # or: podman-compose down

# Stop and remove volumes/networks
docker compose down -v             # or: podman-compose down -v
```

### Compose vs Manual Run Commands

| Concern | Compose | Podman `run` + systemd | Docker `run` + restart policy |
|---------|---------|------------------------|-------------------------------|
| Configuration | Declarative YAML, version-controlled | Flags baked into systemd unit file | Flags on the run command |
| Auto-updates | Cron script (pull + up) | Native `podman auto-update` timer | Watchtower container |
| Boot startup | `restart: unless-stopped` | `systemctl --user enable` | `--restart unless-stopped` + daemon enabled |
| Multi-service (e.g., Caddy) | Single `compose up` starts everything | Separate systemd units per container | Separate `docker run` per container |
| Dev workflow | `--profile dev` for hot-reload | N/A | N/A |

**Recommendation**: Use compose for local development and simple VM deployments. Use manual run + systemd (Podman) or run + Watchtower (Docker) for production VMs where you want native auto-updates and full lifecycle management.
