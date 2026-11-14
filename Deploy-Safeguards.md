Español: [[Controles de deploy|Controles-de-deploy]]

# Deploy Safeguards

Since keel **v0.10.0** the server can announce each deploy, check the service's health, roll back on its own, ask another person to approve, and freeze deploys on a schedule. All of it is **off by default**: an upgraded instance behaves as before until you turn things on.

## Notifications

keel notifies Slack, Discord or any webhook that accepts a JSON `POST`. They can be set up in two ways, and **both work at once**:

- **In the admin**, under **Notificaciones** (admins only): each channel has a kind, URL, events and, optionally, a repo and scope filter (`konectus-io/*`, `prod*`). Channels can be paused, tried with **Probar** and deleted.
- **With environment variables**: `KEEL_SLACK_WEBHOOK_URL`, `KEEL_DISCORD_WEBHOOK_URL` and `KEEL_WEBHOOK_URL` (signed with `KEEL_WEBHOOK_SECRET`). `KEEL_NOTIFY_EVENTS` limits their events. They show in the admin as environment channels and only change in the Environment.

A URL configured in both places gets each event once.

| Event | When |
| --- | --- |
| `deploy.deployed` | The deploy finished (and passed its health check, if it has one) |
| `deploy.failed` | Dokploy failed, timed out, or the health check failed |
| `deploy.ci_failed` | The version's CI failed: nothing is deployed |
| `deploy.expired` | CI didn't report in time, nobody approved it, or a freeze window lasted too long |
| `deploy.rollback` | keel queued an automatic rollback |
| `deploy.approval_requested` · `deploy.approved` · `deploy.rejected` | Approvals |
| `deploy.forced` | Someone deployed inside a freeze window |

Webhook URLs are secrets: the admin only shows them masked (`https://hooks.slack.com/…a1b2`) and they never reach the audit log or the logs. A failing webhook is logged and the deploy carries on.

The generic webhook receives `{ event, at, deploy: { id, repo, tag, sha, scope, status, error, requestedBy }, actor, detail, url, text }` with the `X-Keel-Event` header and, with a secret, `X-Keel-Signature: sha256=<HMAC-SHA256 of the body>`. With `KEEL_PUBLIC_URL` messages link to the app's deploys in the admin.

## Health check and automatic rollback

Per scope, under **Apps → Scopes → Configurar** (maintainer role) or with `PATCH /api/repos/<owner>/<repo>/scopes/<alias>`:

- **Health check**: once Dokploy finishes, keel `GET`s the URL you set (the app may have none, or have it on another path, e.g. `https://api.example.com/healthz`). The deploy is `deployed` on the first healthy answer: the expected status, or any 2xx without one. If it isn't healthy after the **attempts** (5 by default, 10 s apart, 5 s timeout), it is `deploy_failed`.
- **Automatic rollback**: when a deploy of that scope fails (Dokploy, timeout or health check), keel deploys again the last version it left `deployed` there. The rollback skips locks, freeze windows and approvals, and a failed rollback is not rolled back again.

The server's worker does it, so it works even when nobody waits with `keel deploy --wait`.

```bash
curl -X PATCH https://keel.example.com/api/repos/konectus-io/app/scopes/prod \
  -H "Authorization: Bearer $KEEL_TOKEN" -H "Content-Type: application/json" \
  -d '{"healthCheck": {"enabled": true, "url": "https://api.example.com/healthz", "retries": 6}, "autoRollback": true}'
```

## Approvals

With approvals on, each deploy waits for **another member with the maintainer role** on that scope to approve it. Whoever asked for it can't approve it.

- Turn it on for the whole app under **Configuración → Aprobaciones** (app admin); each scope can follow the app, require it or not (**Scopes → Configurar**).
- The deploy waits even after its CI passed, without blocking the scope's other deploys. It can be approved before or after CI.
- Decide in the admin's **Deploys**, with `keel approve <id>` / `keel reject <id> -m "reason"`, or with `POST /api/repos/<owner>/<repo>/deploys/<id>/approve` (or `/reject`, with `{"reason": "…"}`).
- A rejection ends the deploy as `deploy_failed` with the reason. If nobody approves it within `KEEL_APPROVAL_EXPIRY_MINUTES` (24 h by default), it is `expired`.

## Freeze windows

While a window is active keel **refuses new deploys** with a 423 (the CLI's `locked` error) that names the window and says until when, and **holds** the ones already queued: they go out when the window ends, or expire if held longer than `KEEL_CI_EXPIRY_MINUTES`.

Rule kinds, each in its own IANA time zone (the admin suggests `KEEL_TIMEZONE`):

| Kind | Example |
| --- | --- |
| Weekdays with hours | Friday 18:00 → 08:00 (crosses midnight); Sunday 00:00 → 00:00 (the whole day) |
| Date range | 2026-12-20 18:00 → 2027-01-02 08:00 |
| One date | 2026-12-25 all day, or 10:00 to 14:00 |

- **Organization**: under **Congelamientos** (admins only). They apply to every app and **weigh more**: when an organization window and an app window are both active, the organization's is reported and only an admin can force it.
- **App**: in the app's **Configuración** (maintainer).
- Any window can be limited to some scopes (`prod*`).

**Forced deploy**: `keel deploy -s prod -v v1.4.1 --force-freeze "payments hotfix"` (or `"forceReason"` in `POST /api/deploys`). Needs maintainer for an app's window and admin for the organization's, is audited (`deploy.force`) and notified (`deploy.forced`). Outside an active window the flag changes nothing.

## Metrics and logs

- `GET /api/health` queries the database: `{"ok":true,"db":"ok"}`, or a 503 when it doesn't answer.
- `GET /api/metrics` serves Prometheus metrics: deploys by status, deploy duration, Dokploy errors, notifications, health checks and the worker's last tick. It is **off** until you set `KEEL_METRICS_TOKEN`, and then needs `Authorization: Bearer <KEEL_METRICS_TOKEN>`:

  ```yaml
  scrape_configs:
    - job_name: keel
      scheme: https
      metrics_path: /api/metrics
      authorization: { credentials: "<KEEL_METRICS_TOKEN>" }
      static_configs: [{ targets: ["keel.example.com"] }]
  ```

- Server and worker logs are one JSON line per event (`ts`, `level`, `msg` and fields such as `deployId`, `repo`, `scope`). `KEEL_LOG_FORMAT=text` brings back the `[keel] message` form; `KEEL_LOG_LEVEL` filters by level.
