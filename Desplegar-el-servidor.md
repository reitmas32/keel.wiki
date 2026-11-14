English: [[Deploying the Server|Deploying-the-Server]]

# Desplegar el servidor

La API, el admin y el worker de keel corren en **una sola imagen**, `docker.io/getfoundathyon/keel-api`, y en un solo contenedor. La imagen se publica para **linux/amd64 y linux/arm64**. Comparten una base SQLite en el volumen `/data` (o un Postgres). Levanta **una instancia por organización**.

Release actual: **v0.10.0**.

## 1. Crea el servicio Compose

En Dokploy: **Project → Create Service → Compose**. Ponle de nombre `keel` y en **General → Provider** elige **Raw** y pega este compose (es el de [`deploy/docker-compose.yml`](https://github.com/reitmas32/keel/blob/main/deploy/docker-compose.yml)):

```yaml
services:
  keel:
    # Fija la versión: un redeploy nunca cambia de versión solo; sube la tag para actualizar.
    image: docker.io/getfoundathyon/keel-api:v0.10.0
    restart: unless-stopped
    environment:
      DOKPLOY_URL: ${DOKPLOY_URL:?URL de tu Dokploy, p.ej. https://dokploy.example.com}
      DOKPLOY_API_KEY: ${DOKPLOY_API_KEY:?API key de Dokploy (Settings → Profile → API/CLI)}
      KEEL_ADMIN_PASSWORD: ${KEEL_ADMIN_PASSWORD:?Contraseña del admin, mínimo 12 caracteres}
      KEEL_CI_EXPIRY_MINUTES: ${KEEL_CI_EXPIRY_MINUTES:-60}
      KEEL_DEPLOY_TIMEOUT_MINUTES: ${KEEL_DEPLOY_TIMEOUT_MINUTES:-15}
      # optional: la API acepta llamadas sin token, con el rol KEEL_ANONYMOUS_ROLE. required: siempre pide token.
      KEEL_API_AUTH: ${KEEL_API_AUTH:-optional}
      KEEL_ANONYMOUS_ROLE: ${KEEL_ANONYMOUS_ROLE:-deployer}
      # Para Postgres, descomenta estas dos líneas y define POSTGRES_DSN en el Environment.
      # DB_ENGINE: postgres
      # POSTGRES_DSN: ${POSTGRES_DSN:?DSN de Postgres}
    volumes:
      - keel-data:/data
    expose:
      - "3000"

volumes:
  keel-data:
```

- **Versión fija** (`:v0.10.0`), no `:latest`: así un redeploy no cambia de versión sin que lo decidas.
- `keel-data` es un **volumen con nombre**: la base (apps, scopes, tokens de CI, historial) sobrevive a redeploys y actualizaciones de la imagen.
- `expose` abre el puerto 3000 solo dentro de la red de Docker; el acceso desde fuera lo da el dominio del paso 3. No publiques el puerto con `ports`.

## 2. Define las variables de entorno

En la pestaña **Environment** del servicio (Dokploy las escribe en el `.env` del compose):

```env
DOKPLOY_URL=https://dokploy.example.com
DOKPLOY_API_KEY=<api key de Dokploy>
KEEL_ADMIN_PASSWORD=<contraseña larga y aleatoria>
```

| Variable | Requerida | Descripción |
| --- | --- | --- |
| `DOKPLOY_URL` | sí | URL de tu Dokploy |
| `DOKPLOY_API_KEY` | sí | API key de Dokploy (Settings → Profile → API/CLI) |
| `KEEL_ADMIN_PASSWORD` | sí | Contraseña del admin de arranque, mínimo 12 caracteres |
| `KEEL_CI_EXPIRY_MINUTES` | no (60) | Minutos que un deploy espera al CI antes de quedar `expired` |
| `KEEL_DEPLOY_TIMEOUT_MINUTES` | no (15) | Minutos que Dokploy tiene para terminar un deployment |
| `KEEL_DB_PATH` | no (`/data/keel.db`) | Ruta de la base SQLite dentro del contenedor |
| `DB_ENGINE` | no (`sqlite`) | `sqlite` o `postgres` |
| `POSTGRES_DSN` | con `postgres` | `postgres://usuario:contraseña@host:5432/base` |
| `KEEL_API_AUTH` | no (`optional`) | `required`: toda la API (salvo `/health` y `/ci-result`) pide token |
| `KEEL_ANONYMOUS_ROLE` | no (`deployer`) | Rol de las llamadas sin token: `none`, `viewer`, `publisher` o `deployer` |
| `KEEL_TIMEZONE` | no (`UTC`) | Zona horaria IANA que el admin propone para las ventanas de congelamiento |
| `KEEL_APPROVAL_EXPIRY_MINUTES` | no (1440) | Minutos que un deploy espera su aprobación antes de quedar `expired` |
| `KEEL_PUBLIC_URL` | no | URL pública de keel, para enlazar desde las notificaciones |
| `KEEL_SLACK_WEBHOOK_URL` · `KEEL_DISCORD_WEBHOOK_URL` · `KEEL_WEBHOOK_URL` | no | Canales de notificación del entorno (secretos). Ver [[Controles de deploy|Controles-de-deploy]] |
| `KEEL_WEBHOOK_SECRET` | no | Firma el cuerpo de `KEEL_WEBHOOK_URL` (`X-Keel-Signature`) |
| `KEEL_NOTIFY_EVENTS` | no (todos) | Eventos de los canales del entorno, separados por comas |
| `KEEL_METRICS_TOKEN` | no | Activa `GET /api/metrics` y es el bearer token que pide (16+ caracteres) |
| `KEEL_LOG_FORMAT` · `KEEL_LOG_LEVEL` | no (`json`, `info`) | Formato (`json` o `text`) y nivel de los logs |
| `ACCOUNTS_URL` · `ACCOUNTS_PUBLISHABLE_KEY` · `ACCOUNTS_APP_ID` | no (las tres o ninguna) | Login del admin con Foundathyon Accounts (v0.11.0). Ver [[Admin y roles|Admin-y-roles]] |
| `ACCOUNTS_ISSUER` | no (`foundathyon-accounts`) | `iss` de los tokens de Accounts |

Si falta una variable requerida, el deploy del compose falla mostrando su descripción. Para generar la contraseña: `openssl rand -base64 24`. Ver [[Admin y roles|Admin-y-roles]] para `KEEL_API_AUTH` y `KEEL_ANONYMOUS_ROLE`.

Después pulsa **Deploy**.

## 3. Asigna el dominio

En **Domains → Add Domain**:

| Campo | Valor |
| --- | --- |
| Service Name | `keel` |
| Host | `keel.example.com` |
| Path | `/` |
| Container Port | `3000` |
| HTTPS | activado, con Let's Encrypt |

Vuelve a pulsar **Deploy** para que Dokploy aplique el dominio y comprueba:

```bash
curl https://keel.example.com/api/health
# {"ok":true}
```

- El **admin** queda en `https://keel.example.com/`.
- La **API** en `https://keel.example.com/api`: es la URL de `keel login --api-url`.

## Alcance desde GitHub

La GitHub Action de cada repo tiene que poder llegar a `https://<dominio>/api/ci-result`. Con runners hospedados por GitHub, esa ruta debe ser pública (el resto de la API y el admin pueden protegerse aparte). Si keel solo es accesible en una red interna:

- pon un **gateway público** delante de `/ci-result` y guarda su URL con `keel login --ci-api-url` o `keel init --ci-api-url` (va a la variable `KEEL_API_URL` del repo), o
- usa **runners self-hosted** dentro de esa red.

Si los runners no llegan, los deploys se quedan en `waiting_ci` hasta `expired`. Ver [[Vincular un repo|Vincular-un-repo]].

## Usar Postgres en lugar de SQLite

Con `DB_ENGINE=postgres` y `POSTGRES_DSN`, keel guarda todo en Postgres (probado con la 17) y al arrancar crea o migra sus tablas (registradas en `schema_migrations`). Con Postgres puedes correr **varias réplicas**: los cambios de estado de un deploy son atómicos y solo una réplica lo ejecuta en Dokploy. Con SQLite, una sola réplica.

El `deploy/docker-compose.yml` del repo trae comentado un servicio `postgres:17` de ejemplo (con `healthcheck` y `depends_on`). Con un Postgres externo o una base de Dokploy basta con `POSTGRES_DSN`.

### Pasar una instancia existente de SQLite a Postgres

Una sola vez:

1. Detén keel y copia la carpeta de la base fuera del volumen, con sus archivos `-wal` si los hay (p. ej. `docker cp <contenedor>:/data ./keel-data`).
2. Desde un clon del repo de keel, con `pnpm install` hecho:

   ```bash
   pnpm --filter @keel/server db:sqlite-to-postgres "$PWD/keel-data/keel.db" postgres://keel:<contraseña>@<host>:5432/keel
   ```

   Crea las tablas, copia todo en una transacción (si algo falla no escribe nada) e imprime las filas copiadas por tabla. Si Postgres ya tiene datos de keel se niega; `--force` los borra y copia de nuevo.
3. Define `DB_ENGINE=postgres` y `POSTGRES_DSN` en el Environment y redespliega.

## Actualizar keel

1. Mira las [releases](https://github.com/reitmas32/keel/releases).
2. En el compose de Dokploy, cambia la tag fija: `docker.io/getfoundathyon/keel-api:v0.10.0` → la nueva.
3. Pulsa **Deploy**.

keel migra la base al arrancar (SQLite o Postgres); el volumen `keel-data` conserva todo. Por ejemplo, v0.7.0 renombró las tablas `scopes`/`services` a `apps`/`scopes` sin perder deploys, bloqueos, permisos, auditoría ni tokens.

v0.10.0 añade notificaciones, health check y rollback automático, aprobaciones, ventanas de congelamiento y métricas, todo apagado por defecto: actualizar no cambia el comportamiento. Ver [[Controles de deploy|Controles-de-deploy]] y las variables nuevas arriba.

Algunas funciones de la CLI necesitan un servidor reciente: crear apps y rotar tokens con `keel init` requiere **v0.8.0 o posterior**. Mantén el servidor al día con la CLI.

## Primer acceso

Entra al admin dejando el email vacío y con `KEEL_ADMIN_PASSWORD`: eres el admin de arranque (`admin@localhost`). Desde ahí invitas a los miembros. Ver [[Admin y roles|Admin-y-roles]].
