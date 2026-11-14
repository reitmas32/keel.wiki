Español: [[Desplegar el servidor|Desplegar-el-servidor]]

# Deploying the Server

keel's API, admin and worker run from **one image**, `docker.io/getfoundathyon/keel-api`, in a single container, published for **linux/amd64 and linux/arm64**. They share a SQLite database on the `/data` volume (or a Postgres). Run **one instance per organization**.

Current release: **v0.12.0**.

## 1. Create the Compose service

In Dokploy: **Project → Create Service → Compose**. Name it `keel`, choose **Raw** under **General → Provider** and paste this compose (it is [`deploy/docker-compose.yml`](https://github.com/reitmas32/keel/blob/main/deploy/docker-compose.yml)):

```yaml
services:
  keel:
    # Pinned so a redeploy never changes version on its own; bump the tag to upgrade.
    image: docker.io/getfoundathyon/keel-api:v0.12.0
    restart: unless-stopped
    environment:
      DOKPLOY_URL: ${DOKPLOY_URL:?URL of your Dokploy, e.g. https://dokploy.example.com}
      DOKPLOY_API_KEY: ${DOKPLOY_API_KEY:?Dokploy API key (Settings → Profile → API/CLI)}
      KEEL_ADMIN_PASSWORD: ${KEEL_ADMIN_PASSWORD:?Admin password, at least 12 characters}
      KEEL_CI_EXPIRY_MINUTES: ${KEEL_CI_EXPIRY_MINUTES:-60}
      KEEL_DEPLOY_TIMEOUT_MINUTES: ${KEEL_DEPLOY_TIMEOUT_MINUTES:-15}
      # optional: the API accepts calls without a token, with role KEEL_ANONYMOUS_ROLE. required: always asks for a token.
      KEEL_API_AUTH: ${KEEL_API_AUTH:-optional}
      KEEL_ANONYMOUS_ROLE: ${KEEL_ANONYMOUS_ROLE:-deployer}
      # For Postgres, uncomment these two lines and set POSTGRES_DSN in the Environment.
      # DB_ENGINE: postgres
      # POSTGRES_DSN: ${POSTGRES_DSN:?Postgres DSN}
    volumes:
      - keel-data:/data
    expose:
      - "3000"

volumes:
  keel-data:
```

(The repo's file has the same keys with Spanish hint messages.)

- **Pinned tag** (`:v0.12.0`), not `:latest`: a redeploy never changes version unless you decide to.
- `keel-data` is a **named volume**: the database (apps, scopes, CI tokens, history) survives redeploys and image upgrades.
- `expose` opens port 3000 only inside the Docker network; outside access comes from the domain in step 3. Do not publish the port with `ports`.

## 2. Set the environment variables

In the service's **Environment** tab (Dokploy writes them to the compose's `.env`):

```env
DOKPLOY_URL=https://dokploy.example.com
DOKPLOY_API_KEY=<Dokploy API key>
KEEL_ADMIN_PASSWORD=<long random password>
```

| Variable | Required | Description |
| --- | --- | --- |
| `DOKPLOY_URL` | yes | URL of your Dokploy |
| `DOKPLOY_API_KEY` | yes | Dokploy API key (Settings → Profile → API/CLI) |
| `KEEL_ADMIN_PASSWORD` | yes | Bootstrap admin password, at least 12 characters |
| `KEEL_CI_EXPIRY_MINUTES` | no (60) | Minutes a deploy waits for CI before becoming `expired` |
| `KEEL_DEPLOY_TIMEOUT_MINUTES` | no (15) | Minutes Dokploy has to finish a deployment |
| `KEEL_DB_PATH` | no (`/data/keel.db`) | SQLite database path inside the container |
| `DB_ENGINE` | no (`sqlite`) | `sqlite` or `postgres` |
| `POSTGRES_DSN` | with `postgres` | `postgres://user:password@host:5432/db` |
| `KEEL_API_AUTH` | no (`optional`) | `required`: the whole API (except `/health` and `/ci-result`) needs a token |
| `KEEL_ANONYMOUS_ROLE` | no (`deployer`) | Role of calls without a token: `none`, `viewer`, `publisher` or `deployer` |
| `KEEL_TIMEZONE` | no (`UTC`) | IANA time zone the admin suggests for freeze windows |
| `KEEL_APPROVAL_EXPIRY_MINUTES` | no (1440) | Minutes a deploy waits for its approval before it is `expired` |
| `KEEL_PUBLIC_URL` | no | keel's public URL, for links in notifications |
| `KEEL_SLACK_WEBHOOK_URL` · `KEEL_DISCORD_WEBHOOK_URL` · `KEEL_WEBHOOK_URL` | no | Notification channels from the environment (secrets). See [[Deploy Safeguards|Deploy-Safeguards]] |
| `KEEL_WEBHOOK_SECRET` | no | Signs `KEEL_WEBHOOK_URL`'s body (`X-Keel-Signature`) |
| `KEEL_NOTIFY_EVENTS` | no (all) | Comma-separated events for the environment channels |
| `KEEL_METRICS_TOKEN` | no | Turns on `GET /api/metrics` and is the bearer token it asks for (16+ characters) |
| `KEEL_LOG_FORMAT` · `KEEL_LOG_LEVEL` | no (`json`, `info`) | Log format (`json` or `text`) and level |
| `ACCOUNTS_URL` · `ACCOUNTS_PUBLISHABLE_KEY` · `ACCOUNTS_APP_ID` | no (all three or none) | Admin sign-in with Foundathyon Accounts (v0.11.0). See [[Admin and Roles|Admin-and-Roles]] |
| `ACCOUNTS_ISSUER` | no (`foundathyon-accounts`) | `iss` of Accounts' tokens |

If a required variable is missing, the compose deploy fails showing its description. To generate the password: `openssl rand -base64 24`. See [[Admin and Roles|Admin-and-Roles]] for `KEEL_API_AUTH` and `KEEL_ANONYMOUS_ROLE`.

Then press **Deploy**.

## 3. Attach the domain

Under **Domains → Add Domain**:

| Field | Value |
| --- | --- |
| Service Name | `keel` |
| Host | `keel.example.com` |
| Path | `/` |
| Container Port | `3000` |
| HTTPS | on, with Let's Encrypt |

Press **Deploy** again so Dokploy applies the domain, then check:

```bash
curl https://keel.example.com/api/health
# {"ok":true}
```

- The **admin** is at `https://keel.example.com/`.
- The **API** is at `https://keel.example.com/api`: the URL for `keel login --api-url`.

## Reachability from GitHub

Each repo's GitHub Action must be able to reach `https://<domain>/api/ci-result`. With GitHub-hosted runners that route must be public (the rest of the API and the admin can be protected separately). If keel is only reachable on an internal network:

- put a **public gateway** in front of `/ci-result` and save its URL with `keel login --ci-api-url` or `keel init --ci-api-url` (it becomes the repo's `KEEL_API_URL` variable), or
- use **self-hosted runners** inside that network.

If runners can't reach it, deploys sit in `waiting_ci` until they become `expired`. See [[Linking a Repo|Linking-a-Repo]].

## Using Postgres instead of SQLite

With `DB_ENGINE=postgres` and `POSTGRES_DSN`, keel stores everything in Postgres (tested with 17) and creates or migrates its tables on start (tracked in `schema_migrations`). With Postgres you can run **several replicas**: a deploy's state changes are atomic and only one replica runs it against Dokploy. With SQLite, a single replica.

The repo's `deploy/docker-compose.yml` includes a commented-out example `postgres:17` service (with `healthcheck` and `depends_on`). With an external Postgres or a Dokploy database, `POSTGRES_DSN` is enough.

### Moving an existing SQLite instance to Postgres

Once:

1. Stop keel and copy the database folder out of the volume, including any `-wal` files (e.g. `docker cp <container>:/data ./keel-data`).
2. From a clone of the keel repo, after `pnpm install`:

   ```bash
   pnpm --filter @keel/server db:sqlite-to-postgres "$PWD/keel-data/keel.db" postgres://keel:<password>@<host>:5432/keel
   ```

   It creates the tables, copies everything in one transaction (nothing is written if anything fails) and prints the rows copied per table. It refuses if Postgres already has keel data; `--force` wipes it and copies again.
3. Set `DB_ENGINE=postgres` and `POSTGRES_DSN` in the Environment and redeploy.

## Upgrading keel

1. Check the [releases](https://github.com/reitmas32/keel/releases).
2. In the Dokploy compose, change the pinned tag: `docker.io/getfoundathyon/keel-api:v0.12.0` → the new one.
3. Press **Deploy**.

keel migrates its database on start (SQLite or Postgres); the `keel-data` volume keeps everything. For example, v0.7.0 renamed the `scopes`/`services` tables to `apps`/`scopes` without losing deploys, locks, grants, audit entries or tokens.

v0.11.0 adds notifications, health check and automatic rollback, approvals, freeze windows and metrics, all off by default: upgrading doesn't change how keel behaves. See [[Deploy Safeguards|Deploy-Safeguards]] and the new variables above.

Some CLI features need a recent server: creating apps and rotating tokens with `keel init` requires **v0.8.0 or later**. Keep the server current with the CLI.

## First sign-in

Sign in to the admin leaving the email empty and using `KEEL_ADMIN_PASSWORD`: you are the bootstrap admin (`admin@localhost`). From there you invite members. See [[Admin and Roles|Admin-and-Roles]].
