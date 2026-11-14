English: [[Deploy Safeguards|Deploy-Safeguards]]

# Controles de deploy

Desde keel **v0.10.0** el servidor puede avisar de cada deploy, comprobar la salud del servicio, revertir solo, pedir la aprobación de otra persona y congelar los deploys en horarios fijos. Todo está **apagado por defecto**: una instancia que se actualiza se comporta igual que antes hasta que lo activas.

## Notificaciones

keel avisa a Slack, Discord o a cualquier webhook que acepte un `POST` con JSON. Hay dos formas de configurarlas, y **las dos funcionan a la vez**:

- **En el admin**, en **Notificaciones** (solo admins): cada canal tiene tipo, URL, eventos y, si quieres, un filtro de repos y scopes (`konectus-io/*`, `prod*`). Se pueden pausar, probar con **Probar** y eliminar.
- **Con variables de entorno**: `KEEL_SLACK_WEBHOOK_URL`, `KEEL_DISCORD_WEBHOOK_URL` y `KEEL_WEBHOOK_URL` (con `KEEL_WEBHOOK_SECRET` para firmarlo). `KEEL_NOTIFY_EVENTS` limita sus eventos. Aparecen en el admin como “Canales del entorno” y solo se cambian en el Environment.

Si la misma URL está en los dos sitios, recibe cada aviso una sola vez.

| Evento | Cuándo |
| --- | --- |
| `deploy.deployed` | El deploy terminó (y pasó su health check, si tiene) |
| `deploy.failed` | Dokploy falló, se pasó del tiempo o falló el health check |
| `deploy.ci_failed` | El CI de la versión falló: no se despliega |
| `deploy.expired` | El CI no avisó a tiempo, nadie lo aprobó o una ventana de congelamiento duró demasiado |
| `deploy.rollback` | keel encoló un rollback automático |
| `deploy.approval_requested` · `deploy.approved` · `deploy.rejected` | Aprobaciones |
| `deploy.forced` | Alguien desplegó dentro de una ventana de congelamiento |

Las URLs de webhook son secretos: el admin solo las muestra enmascaradas (`https://hooks.slack.com/…a1b2`) y no aparecen en la auditoría ni en los logs. Si un webhook falla, keel lo registra en el log y el deploy sigue igual.

El webhook genérico recibe `{ event, at, deploy: { id, repo, tag, sha, scope, status, error, requestedBy }, actor, detail, url, text }` con los headers `X-Keel-Event` y, con secreto, `X-Keel-Signature: sha256=<HMAC-SHA256 del cuerpo>`. Con `KEEL_PUBLIC_URL` los mensajes enlazan a los deploys de la app en el admin.

## Health check y rollback automático

Por scope, en **Apps → Scopes → Configurar** (rol maintainer) o con `PATCH /api/repos/<owner>/<repo>/scopes/<alias>`:

- **Health check**: cuando Dokploy termina, keel hace `GET` a la URL que indiques (la app puede no tener uno o tenerlo en otra ruta, p. ej. `https://api.example.com/healthz`). El deploy queda `deployed` con la primera respuesta sana: el código esperado o cualquier 2xx si no indicas uno. Si tras los **intentos** (5 por defecto, cada 10 s, con 5 s de timeout) no responde bien, queda `deploy_failed`.
- **Rollback automático**: si un deploy de ese scope falla (Dokploy, timeout o health check), keel vuelve a desplegar la última versión que dejó `deployed` ahí. El rollback no pasa por bloqueos, ventanas ni aprobaciones, y si también falla no se revierte otra vez.

Lo hace el worker del servidor, así que funciona aunque nadie esté esperando con `keel deploy --wait`.

```bash
curl -X PATCH https://keel.example.com/api/repos/konectus-io/app/scopes/prod \
  -H "Authorization: Bearer $KEEL_TOKEN" -H "Content-Type: application/json" \
  -d '{"healthCheck": {"enabled": true, "url": "https://api.example.com/healthz", "retries": 6}, "autoRollback": true}'
```

## Aprobaciones

Con la aprobación activa, cada deploy espera a que **otro miembro con rol maintainer** en ese scope lo apruebe. Quien lo pidió no puede aprobarlo.

- Se activa para toda la app en **Configuración → Aprobaciones** (admin de la app) y cada scope puede seguir a la app, exigirla o no exigirla (**Scopes → Configurar**).
- El deploy espera aunque su CI ya haya pasado, sin bloquear los demás deploys del scope. Se aprueba antes o después del CI.
- Se decide en **Deploys** del admin, con `keel approve <id>` / `keel reject <id> -m "motivo"`, o con `POST /api/repos/<owner>/<repo>/deploys/<id>/approve` (o `/reject`, con `{"reason": "…"}`).
- Un rechazo termina el deploy como `deploy_failed` con el motivo. Si nadie lo aprueba en `KEEL_APPROVAL_EXPIRY_MINUTES` (24 h por defecto), queda `expired`.

## Ventanas de congelamiento

Mientras una ventana está activa, keel **rechaza los deploys nuevos** con 423 (en la CLI, error `locked`) diciendo qué ventana es y hasta cuándo, y **retiene** los que ya estaban en cola: salen al terminar la ventana, o expiran si siguen retenidos más de `KEEL_CI_EXPIRY_MINUTES`.

Tipos de regla, cada una en su zona horaria IANA (la del admin es `KEEL_TIMEZONE`):

| Tipo | Ejemplo |
| --- | --- |
| Días de la semana con horario | Viernes 18:00 → 08:00 (cruza la medianoche); domingo 00:00 → 00:00 (todo el día) |
| Rango de fechas | 2026-12-20 18:00 → 2027-01-02 08:00 |
| Una fecha | 2026-12-25 todo el día, o de 10:00 a 14:00 |

- **De la organización**: en **Congelamientos** (solo admins). Aplican a todas las apps y **pesan más**: si hay una de la organización y otra de la app activas, se informa la de la organización y solo un admin puede forzarla.
- **De una app**: en la **Configuración** de la app (maintainer).
- Cualquiera puede limitarse a algunos scopes (`prod*`).

**Deploy forzoso**: `keel deploy -s prod -v v1.4.1 --force-freeze "hotfix de pagos"` (o `"forceReason"` en `POST /api/deploys`). Necesita rol maintainer para una ventana de la app y admin para una de la organización, queda en la auditoría (`deploy.force`) y se notifica (`deploy.forced`). Fuera de una ventana activa, el flag no cambia nada.

## Métricas y logs

- `GET /api/health` consulta la base de datos: `{"ok":true,"db":"ok"}`, o 503 si no responde.
- `GET /api/metrics` sirve métricas en formato Prometheus: deploys por estado, duración de los deploys, errores de Dokploy, notificaciones, health checks y la última vuelta del worker. Está **apagado** hasta que defines `KEEL_METRICS_TOKEN`, y entonces pide `Authorization: Bearer <KEEL_METRICS_TOKEN>`:

  ```yaml
  scrape_configs:
    - job_name: keel
      scheme: https
      metrics_path: /api/metrics
      authorization: { credentials: "<KEEL_METRICS_TOKEN>" }
      static_configs: [{ targets: ["keel.example.com"] }]
  ```

- Los logs del servidor y del worker son una línea JSON por evento (`ts`, `level`, `msg` y campos como `deployId`, `repo`, `scope`). `KEEL_LOG_FORMAT=text` vuelve al formato `[keel] mensaje`; `KEEL_LOG_LEVEL` filtra por nivel.
