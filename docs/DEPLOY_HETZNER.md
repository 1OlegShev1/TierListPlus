# Deploy TierListPlus on Hetzner

This setup runs:
- `app` (Next.js + Prisma) on internal Docker network only
- `db` (PostgreSQL)
- `caddy` (public HTTPS on ports `80/443`)
- `uploads_data` Docker volume mounted at `/app/public/uploads` inside `app`

Deploy flow runs database migrations once per release before starting `app`.

## One-time server setup

1. Create a Hetzner Cloud server (`hel1`, Ubuntu 24.04, `CX23` is enough).
2. Add your SSH key and connect as `root` for the initial bootstrap only.
3. Install Docker:

```bash
apt update && apt upgrade -y
apt install -y ca-certificates curl openssl rsync ufw fail2ban unattended-upgrades
curl -fsSL https://get.docker.com | sh
docker --version
docker compose version
```

4. Copy repo to server:

```bash
mkdir -p /opt/tierlistplus
```

5. Create `/opt/tierlistplus/.env.production`:

```dotenv
APP_DOMAIN=tierlistplus.com
POSTGRES_DB=tierlistplus
POSTGRES_USER=tierlistplus
POSTGRES_PASSWORD=<32-char-random>
SESSION_SECRET=<64-char-random>
SESSION_SECRET_PREVIOUS=
```

Generate secrets:

```bash
openssl rand -base64 48 | tr -dc 'A-Za-z0-9' | head -c 32; echo
openssl rand -base64 96 | tr -dc 'A-Za-z0-9' | head -c 64; echo
```

To rotate `SESSION_SECRET` without logging everyone out:
1. Move the old `SESSION_SECRET` value to `SESSION_SECRET_PREVIOUS`.
2. Generate and set a new `SESSION_SECRET`.
3. Deploy once so valid old cookies are accepted and re-signed with the new secret.
4. After the rotation window, remove `SESSION_SECRET_PREVIOUS` and deploy again.

Lock down the file:

```bash
chmod 600 /opt/tierlistplus/.env.production
```

6. Cloudflare DNS:
- `A` record `@` -> server IPv4
- Proxy status: `DNS only` for initial certificate issuance

7. Firewall on server:

```bash
ufw allow OpenSSH
ufw allow 80/tcp
ufw allow 443/tcp
ufw --force enable
ufw status numbered
```

8. Harden SSH before closing your first root session:

```bash
cat >/etc/ssh/sshd_config.d/60-hardening.conf <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
PermitRootLogin prohibit-password
X11Forwarding no
AllowAgentForwarding no
AllowTcpForwarding no
PermitTunnel no
ClientAliveInterval 300
ClientAliveCountMax 2
MaxAuthTries 3
EOF
sshd -t
systemctl reload ssh
ssh -o PreferredAuthentications=publickey root@<server-ip> 'echo ssh-ok'
```

9. Create a dedicated admin user, copy your SSH key, and disable root SSH after verifying the new login:

```bash
adduser --disabled-password --gecos '' tieradmin
usermod -aG sudo tieradmin
install -d -m 700 -o tieradmin -g tieradmin /home/tieradmin/.ssh
install -m 600 -o tieradmin -g tieradmin /root/.ssh/authorized_keys /home/tieradmin/.ssh/authorized_keys
cat >/etc/sudoers.d/90-tieradmin <<'EOF'
tieradmin ALL=(ALL) NOPASSWD:ALL
EOF
chmod 440 /etc/sudoers.d/90-tieradmin
visudo -cf /etc/sudoers.d/90-tieradmin
ssh -o PreferredAuthentications=publickey tieradmin@<server-ip> 'whoami && sudo -n whoami'
sed -i 's/^PermitRootLogin .*/PermitRootLogin no/' /etc/ssh/sshd_config.d/60-hardening.conf
sshd -t
systemctl reload ssh
```

This project currently uses passwordless `sudo` for `tieradmin` so the deploy and monitoring scripts can run non-interactively. Treat that as an operational convenience, not a final hardening state.

10. Enable `fail2ban` for SSH:

```bash
cat >/etc/fail2ban/jail.d/sshd.local <<'EOF'
[sshd]
enabled = true
backend = systemd
maxretry = 5
findtime = 10m
bantime = 1h
EOF
systemctl enable --now fail2ban
fail2ban-client status sshd
```

## Deploy from your local machine

Run this from repo root:

```bash
./scripts/deploy-hetzner.sh
```

Default target host is `tieradmin@100.120.76.1` (Tailscale SSH path). You can override:

```bash
./scripts/deploy-hetzner.sh tieradmin@<new-ip> /opt/tierlistplus
```

What script does:
1. `rsync` project to server (keeps remote `.env.production`, skips repo docs and repo-side upload files)
2. pauses `tierlistplus-healthcheck.timer` for the deploy window (when installed) to avoid false alerts during app restart
3. builds `app` + `migrate` images
4. starts `db` and waits for healthcheck
5. runs one-off Prisma migrations (`migrate` service)
6. starts `app` and `caddy`
7. prints service status and runs one immediate post-deploy healthcheck

Important: production uploads are stored in the named `uploads_data` Docker volume, not in the checked-out repo tree. The deploy script intentionally excludes `public/uploads/*` from sync so local development files do not overwrite production assets.

## Verify

```bash
curl -I https://tierlistplus.com
ssh tieradmin@100.120.76.1 "sudo docker compose --profile with-domain --env-file /opt/tierlistplus/.env.production -f /opt/tierlistplus/docker-compose.prod.yml ps"
```

## Logs

```bash
ssh tieradmin@100.120.76.1 "sudo docker compose --profile with-domain --env-file /opt/tierlistplus/.env.production -f /opt/tierlistplus/docker-compose.prod.yml logs -f app"
ssh tieradmin@100.120.76.1 "sudo docker compose --profile with-domain --env-file /opt/tierlistplus/.env.production -f /opt/tierlistplus/docker-compose.prod.yml logs -f caddy"
```

For lost ownership, unexpected user recreation, or missing administrator access, follow the
[identity incident operator runbook](IDENTITY_INCIDENT_2026-07-19.md) before changing roles or
deleting users.

## Monitoring

Install the built-in healthcheck timer from your local machine:

```bash
./scripts/install-monitoring-hetzner.sh
```

What it configures:
- healthcheck timer every 5 minutes
- upload garbage-collection timer daily

Healthcheck verifies:
- public HTTPS response from `https://tierlistplus.com`
- `app`, `db`, and `caddy` container state
- root filesystem usage stays below `85%`
- optional CPU pressure threshold (`90%` by default)

You can tune healthcheck thresholds without editing service units by creating
`/etc/tierlistplus/healthcheck.env` on the VPS, for example:

```dotenv
DISK_MAX_USAGE=90
CPU_CHECK_ENABLED=true
CPU_MAX_USAGE=95
CPU_SAMPLE_COUNT=4
CPU_REQUIRED_BREACHES=4
```

The Telegram failure alert now sends a concise summary with:
- failing check reasons (for example `cpu`)
- current app/db/caddy state
- disk usage and CPU sample summary

Inspect the latest result:

```bash
ssh tieradmin@100.120.76.1 "sudo systemctl --no-pager --full status tierlistplus-healthcheck.service"
ssh tieradmin@100.120.76.1 "sudo journalctl -u tierlistplus-healthcheck.service -n 50 --no-pager"
ssh tieradmin@100.120.76.1 "sudo journalctl -u tierlistplus-healthcheck.service -f"
ssh tieradmin@100.120.76.1 "sudo systemctl list-timers tierlistplus-healthcheck.timer --all"
```

## Cleanup unattached uploads

Run the upload cleanup manually:

```bash
ssh tieradmin@100.120.76.1 "sudo docker compose --profile with-domain --env-file /opt/tierlistplus/.env.production -f /opt/tierlistplus/docker-compose.prod.yml exec -T app node scripts/cleanup-orphan-uploads.mjs"
```

The monitoring installer also sets up a daily systemd timer (`tierlistplus-upload-gc.timer`).
Inspect it:

```bash
ssh tieradmin@100.120.76.1 "sudo systemctl --no-pager --full status tierlistplus-upload-gc.timer"
ssh tieradmin@100.120.76.1 "sudo journalctl -u tierlistplus-upload-gc.service -n 50 --no-pager"
```

This cleanup operates on the same `uploads_data` volume mounted into the app container.

## Backup database

Automated off-box backup is installed as `tierlistplus-db-backup.timer` and `tierlistplus-db-backup.service`.
The backup job:
- streams PostgreSQL dump and uploads archive directly to UM890 over Tailscale
- verifies checksums remotely
- prunes backups older than `KEEP_DAYS` (default `21`)

The Tailscale ping preflight is advisory. If discovery pings time out, the job
still tries authenticated SSH with retries; a failed SSH setup stops the backup.

The mini PC also runs a local safety prune timer:

```bash
systemctl list-timers tierlistplus-backup-prune.timer --all
systemctl status tierlistplus-backup-prune.service
```

That timer deletes old TierListPlus backup files under
`/home/homeadmin/backups/tierlistplus` and stale `.partial` files if the VPS
backup job failed before it could run its own prune step.

Inspect latest runs:

```bash
ssh tieradmin@100.120.76.1 "sudo systemctl --no-pager --full status tierlistplus-db-backup.timer"
ssh tieradmin@100.120.76.1 "sudo journalctl -u tierlistplus-db-backup.service -n 50 --no-pager"
```

Manual one-off DB dump command (optional):

```bash
ssh tieradmin@100.120.76.1 "sudo sh -lc 'cd /opt/tierlistplus && docker compose --env-file .env.production -f docker-compose.prod.yml exec -T db sh -lc '\\''pg_dump -U \"\$POSTGRES_USER\" \"\$POSTGRES_DB\"'\\'' > /root/tierlistplus-\$(date +%F).sql'"
```

## Cleanup and retention

The VPS and mini PC rely on the standard Ubuntu cleanup timers for OS logs and
temporary files:

```bash
systemctl list-timers logrotate.timer systemd-tmpfiles-clean.timer --all
journalctl --disk-usage
```

Both machines should keep a journald cap in
`/etc/systemd/journald.conf.d/90-tierlistplus-retention.conf`:

```ini
[Journal]
SystemMaxUse=512M
SystemKeepFree=2G
MaxRetentionSec=30day
```

The VPS should also keep Docker JSON log rotation configured in
`/etc/docker/daemon.json`:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "5"
  }
}
```

Docker reads this setting when the daemon starts, so existing containers may
need a normal maintenance restart or redeploy before every container is using
the limit.

## System package auto-updates

`unattended-upgrades` is installed and enabled by this setup, but the current default
rules only apply updates from:
- `${distro_id}:${distro_codename}`
- `${distro_id}:${distro_codename}-security`
- Ubuntu ESM security pockets

That means updates from `noble-updates` and third-party repos (for example Docker CE
and Tailscale) are typically not auto-installed unless you extend
`/etc/apt/apt.conf.d/50unattended-upgrades` to include those origins.

To auto-apply `noble-updates` + Docker + Tailscale as well, add a local override:

```bash
cat >/etc/apt/apt.conf.d/52-tierlistplus-unattended-upgrades <<'EOF'
Unattended-Upgrade::Origins-Pattern {
        "o=Ubuntu,a=noble";
        "o=Ubuntu,a=noble-security";
        "o=Ubuntu,a=noble-updates";
        "o=UbuntuESMApps,a=noble-apps-security";
        "o=UbuntuESM,a=noble-infra-security";
        "o=Docker,a=noble";
        "o=Tailscale";
};
EOF
chmod 644 /etc/apt/apt.conf.d/52-tierlistplus-unattended-upgrades
```

Quick checks:

```bash
ssh tieradmin@100.120.76.1 "sudo systemctl list-timers --all apt-daily.timer apt-daily-upgrade.timer --no-pager"
ssh tieradmin@100.120.76.1 "sudo unattended-upgrade --dry-run --debug"
ssh tieradmin@100.120.76.1 "sudo apt-get update -qq && apt list --upgradable"
```

## Future Roadmap

Planned follow-up work for the production environment:
- add scheduled restore drills so backups are verified instead of assumed
- connect the VPS, admin laptop, and mini PC over a private network such as Tailscale or WireGuard
- restrict Hetzner Cloud SSH access to trusted sources after the private admin path is in place
- replace blanket `NOPASSWD:ALL` with command-scoped sudoers entries or a root-owned deploy wrapper
- extend container hardening further where practical (for example, evaluate additional PostgreSQL restrictions and Docker daemon defaults)
- replace the `curl | sh` Docker bootstrap step with a pinned package-repository install path
- expand monitoring with external uptime alerts, disk-pressure alerts, and certificate expiry alerts
