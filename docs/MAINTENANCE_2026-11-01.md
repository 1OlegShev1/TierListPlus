# Maintenance — 2026-11-01

## Application

Updated all direct dependencies and development tools to their newest stable npm
releases, including Next.js 16.4.3, React 19.3.1, Prisma 7.10.1, TypeScript 7.0.2,
Vitest 5.0.5, Tailwind CSS 4.3.3, and Biome 2.6.4. Prisma's npm `latest` tag points
to 8.0.0-rc.29; this prerelease was deliberately excluded.

Retained upstream security overrides and updated the dependency lockfile. Migrated Biome's config
and renamed the Vitest config to `.mts` for native ESM loading. Docker stages now
use Node.js 26 LTS. The migration image reuses the exact locked production
dependencies, including security overrides, instead of installing Prisma globally.

Production source and Prisma files matched the repository. Preserved the existing
production AsterLink reverse proxy and the advisory backup discovery ping behavior
in the repository so future deployments retain them.

Validation:

- Production build and standalone TypeScript check passed.
- Lint passed; all 438 tests in 85 files passed.
- Coverage thresholds passed: 90.30% statements, 72.18% branches, 92.24% functions,
  and 93.03% lines.
- Both full and production-only npm audits reported zero vulnerabilities.
- All direct packages are current stable releases; `npm outdated` only lists the
  deliberately excluded Prisma release candidate.

## Backups and rollback

The scheduled backup to UM890 succeeded on November 1 at 03:38 UTC. Its destination,
`100.80.53.62`, was unreachable during maintenance, including an authenticated SSH
connection attempt. A fresh logical database dump and uploads archive were saved
to both locations below, with SHA-256 checksums verified after copying:

- VPS: `/var/backups/tierlistplus/maintenance-20261101/`
- Workstation: `C:/Users/Zzap/Backups/TierListPlus/maintenance-20261101/`

The VPS backup also contains `release.tgz`, an archive of the prior deployed files
excluding `.env.production` and repo-side uploads. Production secrets stay in the
existing server environment file. The prior application image is retained as
`tierlistplus-app:pre-maintenance-20261101`.

The normal off-box backup destination was restored during the follow-up below.
Maintenance backups do not replace the normal retention process.

Maintenance command output is retained on the VPS at
`/var/log/tierlistplus-maintenance-20261101.log`.

## VPS deployment

Ubuntu 24.04 LTS package indexes were refreshed and `apt-get upgrade` completed
with no pending upgrades. After the user approved the brief interruption to both
TierList+ and AsterLink, the VPS was rebooted from kernel 6.8.0-142-generic to
6.8.0-147-generic. No further reboot is pending.

The deployed application runs Node.js 26.13.0, Next.js 16.4.3, React 19.3.1, and
Prisma 7.10.1. PostgreSQL was refreshed within version 17, from 17.9 to 17.11;
Caddy was refreshed from 2.11.1 to 2.11.7. The migration command completed with
the new locked Prisma CLI before the application was restarted.

Public pages and database-backed listing APIs returned HTTP 200. Anonymous
access to `/api/users/session` correctly returned HTTP 401.

Both applications' healthcheck services passed before reboot. AsterLink's page
and Matrix client versions endpoint also returned HTTP 200. Build cache cleanup
recovered 8.617 GB, returning the root filesystem to 51% usage while retaining
the tagged application rollback image.

The manual backup attempt was stopped after confirming that UM890 was unreachable.
Its automatic failure notification encountered an HTTP 504 from Telegram;
notification delivery for that attempt could not be confirmed. The normal backup
and monitoring timers remain enabled.

After reboot, all eight containers recovered; all containers with healthchecks
reported healthy. Both application healthcheck services passed again, and the
public pages, listing APIs, AsterLink page, and Matrix versions endpoint all
returned HTTP 200. No systemd units were failed. Docker, Tailscale, fail2ban, and
unattended upgrades were active. Disk usage was 51%, with about 18 GB available;
available memory immediately after reboot was about 2.8 GiB.

The TierList+ TLS certificate was valid through January 23, 2027. Ubuntu had no
pending package upgrades after the reboot. The maintenance commit includes the
existing monitoring installer change that removes routine backup-success alerts
while retaining failure alerts. Local `mcps/` files are generated Grok task-tool
metadata with no application references; they are excluded from Git and Docker
build contexts.

## Backup connectivity follow-up

The owner confirmed that the home router had been rebooted earlier in the day
and UM890 did not automatically reconnect. The owner later logged into UM890,
performed updates, and interacted with the machine as connectivity returned.

UM890's previous-boot logs confirm the Wi-Fi link to `Zzap-ax` was lost at
10:32:53 Europe/Oslo. NetworkManager then reported `ssid-not-found` at 10:33:09.
Both Ethernet interfaces were disconnected, leaving no working network route
for Tailscale or backups. Wi-Fi reconnected at 18:15:43. A separate local reboot
followed at 18:16; the machine booted at 18:17 on kernel 7.0.0-42-generic.

The saved Wi-Fi profile already enables autoconnect and unlimited reconnect
attempts; Wi-Fi power saving is disabled. The profile has no user-session
restriction and its password flags do not require a user secret agent. The
underlying Netplan profile was last modified on September 20. These checks
establish the network failure and recovery, but do not prove why NetworkManager
failed to recover automatically after the router returned. Wi-Fi settings were
not changed or deliberately disconnected during this investigation.

After recovery, the VPS could authenticate to UM890 again. A fresh run of
`tierlistplus-db-backup.service` completed successfully at 18:18 Europe/Oslo.
Both database and upload archives were transferred to the normal destination
and verified by checksums. The earlier unreachable-backup follow-up is resolved;
automatic Wi-Fi recovery after a future router outage remains unverified.

Setup checks used fetched HomeAgent `origin/main` notes. Its Windows checkout had
pre-existing edits and was one commit behind; those edits were preserved without
merging or modifying that repository.

Before committing, incorporated four existing commits from `origin/master`,
including the already-published shared Caddy routing and backup SSH fixes. Kept
their security override policy while updating package versions. The resulting
lockfile resolves the same package versions verified during deployment.
