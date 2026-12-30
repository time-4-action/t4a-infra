# Slack alerts (both servers)

Both servers post to one Slack channel, `#t4a-server`, as the Slack app "t4a server"
(`A0CBTNA1RGD` in the `t4a-talk` workspace, manifest in `slack-app-manifest.json`):
right away when a backup fails, and with a summary every morning at 05:00 UTC
(06:00 CET, 07:00 CEST).

| Server | Hostname in Slack | What alerts |
|---|---|---|
| t4a (Hetzner, `77.42.42.60`) | `time-4-action-production` | `pg-backup` and `t4a-backup` crons, via `t4a-run` |
| t2 (T-2, `194.28.111.245`) | `t4a-instance` | `t4a-backup.service` and `t4a-backup-maintenance.service`, via `OnFailure=` |

The daily summary (`t4a-daily`) lists each backup with its time and size, and flags
(red) any nightly backup older than 26 h, so a backup that silently never ran also shows.
On t4a it covers pgBackRest (latest base backup, restore window, WAL archiving),
and restic; on t2 the restic snapshot per tag (`mariadb`,
`wordpress`, `mongodb`, `configs`) and the last result of `t4a-backup.service`.
On both: any cron job run through `t4a-run` whose last run failed (`/var/lib/t4a-run/<name>`;
a fresh snapshot alone doesn't mean the job finished, see 2026-10-25 below), disk over 80 %,
RAM under 10 % available, unhealthy or restarting containers.

2026-10-25 to 2026-11-02: a `restic` killed during setup left its lock in `restic/t4a-production`.
Every night the snapshot was still made, but `forget --prune` failed on the lock, so `t4a-backup`
exited 1 (posted to Slack each night) while the summary said "all OK". `t4a-backup` now runs
`restic unlock` first (only removes locks whose process is gone) and `--retry-lock 30m`.
If a whole server is down, nothing posts at all: that needs an outside check
(push monitors such as healthchecks.io, `/etc/t4a-heartbeat.env` in `servers/t4a/README.md`; not set up yet).

## Files

| File | Installed as | On |
|---|---|---|
| `t4a-slack` | `/usr/local/bin/t4a-slack "text"`: posts one message | both |
| `t4a-run` | `/usr/local/bin/t4a-run <name> <cmd...>`: runs a cron job into `/var/log/<name>.log`, posts its last 15 lines if it fails, records the exit code in `/var/lib/t4a-run/<name>` | both |
| `t4a-daily`, `t4a-daily.cron` | `/usr/local/bin/t4a-daily`, `/etc/cron.d/t4a-daily` | both |
| `t4a-backup-metrics`, `t4a-backup-metrics.cron` | `/usr/local/bin/t4a-backup-metrics`, `/etc/cron.d/t4a-backup-metrics`: hourly at :50 writes each backup's time and size to `/var/lib/t4a-metrics/backups.prom` for Grafana (Backups on the Overview, "Backup missed" alert) | both |
| `t4a-cleanup`, `t4a-cleanup.cron` | `/usr/local/bin/t4a-cleanup`, `/etc/cron.d/t4a-cleanup`: at 04:30 removes Docker images no container uses except the 2 newest per repository, untagged images, build cache older than 48 h, journal over 200 MB and the package cache | both |
| `t4a-order-alerts`, `t4a-order-alerts.cron` | `/usr/local/bin/t4a-order-alerts`, `/etc/cron.d/t4a-order-alerts`: every 5 minutes posts order problems newly opened in Recharge Hub and the MetaKocka connector (kind, shop and order number, no customer data). Log: `/var/log/t4a-order-alerts.log`. Try it without posting: `SINCE=2026-12-01 t4a-order-alerts --dry-run` | t4a |
| `t4a-unit-failed`, `t4a-alert@.service` | `/usr/local/bin/`, `/etc/systemd/system/` | t2 |
| `on-failure.conf` | `/etc/systemd/system/t4a-backup.service.d/t4a-alert.conf` and the same for `t4a-backup-maintenance.service` | t2 |

t4a's backup crons (`servers/t4a/postgres/pg-backup.cron`, `servers/t4a/backup/t4a-backup.cron`)
call their scripts through `t4a-run`.

Not in git, only on each server: `/etc/t4a-slack.env`, mode 600:
```
SLACK_BOT_TOKEN=xoxb-...      # api.slack.com/apps/A0CBTNA1RGD → OAuth & Permissions → Bot User OAuth Token
SLACK_CHANNEL=t4a-server      # optional; any public channel works without inviting the bot (chat:write.public)
```
Without it every script still runs and prints the message to stderr instead.
The app was created with `slack app install` from a folder holding the manifest; to change
its scopes, edit the manifest in the app's settings page and reinstall.
The same app has the `/maintenance` slash command (scope `commands`), served by
`/srv/maintenance` on t4a, from the repo time-4-action/t4a-maintenance.

## Install or update

```
cd servers/alerts
scp t4a-slack t4a-run t4a-daily t4a-cleanup t4a-backup-metrics t4a:/usr/local/bin/ \
  && scp t4a-daily.cron t4a:/etc/cron.d/t4a-daily && scp t4a-cleanup.cron t4a:/etc/cron.d/t4a-cleanup \
  && scp t4a-backup-metrics.cron t4a:/etc/cron.d/t4a-backup-metrics
ssh t4a 'chmod 755 /usr/local/bin/t4a-slack /usr/local/bin/t4a-run /usr/local/bin/t4a-daily /usr/local/bin/t4a-cleanup /usr/local/bin/t4a-backup-metrics'

scp t4a-slack t4a-run t4a-daily t4a-cleanup t4a-backup-metrics t4a-unit-failed t4a-alert@.service on-failure.conf t4a-daily.cron t4a-cleanup.cron t4a-backup-metrics.cron t4a-t2:/tmp/
ssh t4a-t2 'cd /tmp && sudo install -m 755 t4a-slack t4a-run t4a-daily t4a-cleanup t4a-backup-metrics t4a-unit-failed /usr/local/bin/ \
  && sudo install -m 644 t4a-alert@.service /etc/systemd/system/ && sudo install -m 644 t4a-daily.cron /etc/cron.d/t4a-daily \
  && sudo install -m 644 t4a-cleanup.cron /etc/cron.d/t4a-cleanup && sudo install -m 644 t4a-backup-metrics.cron /etc/cron.d/t4a-backup-metrics \
  && for u in t4a-backup t4a-backup-maintenance; do sudo install -D -m 644 on-failure.conf /etc/systemd/system/$u.service.d/t4a-alert.conf; done \
  && sudo systemctl daemon-reload'
```
t2 is reached as `almalinux` with sudo (`ssh t4a-t2`); t4a as `root`.

## Test

- Summary now: `ssh t4a t4a-daily`, `ssh t4a-t2 sudo t4a-daily`
- Cleanup now: `ssh t4a-t2 sudo t4a-run t4a-cleanup t4a-cleanup; ssh t4a-t2 tail -3 /var/log/t4a-cleanup.log`
- Failure alert: `ssh t4a 't4a-run alert-test false; rm /var/log/alert-test.log'`,
  `ssh t4a-t2 sudo systemctl start t4a-alert@t4a-backup.service`
