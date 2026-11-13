Español: [[Operar Dokploy|Operar-Dokploy]]

# Operating Dokploy

The same CLI operates Dokploy with your API key, for everything that isn't deploying a version: reading logs, env, Composes, domains and databases, and changing infrastructure. It comes from [dokploy-agent](https://github.com/reitmas32/agentic-dokploy).

> **Rules**
> - **Reads never show secrets.** Env: keys and lengths; logs and responses: redacted.
> - **Every change is a plan** that expires, is approved by a person and is applied **once** with its token. One plan, one approval, one `apply`.
> - **Values never go on the command line.** There is no `--set KEY=value`, on purpose.
> - **No deletes.** Services, databases, volumes, mounts or domains are removed in the Dokploy panel.
> - **A keel scope deploys through keel** (`keel_managed`, see below).

Needs the Dokploy configuration in `~/.keel/dokploy/` (see [[Installation]]). These commands print JSON.

## Which instance, which service

Without `--target`, the instance comes from `KEEL_TARGET`, then from the current folder (the instance whose `DOKPLOY_PATHS` contains it), then from the one marked `default = true`, then from a lone instance. `keel context` says which one it chose and why. A plain `org` works only when that organization has a single instance called `production`.

A service is named `name`, `environment/name` or `project/environment/name` (e.g. `shop/production/api`). When a name is ambiguous, keel answers `service_ambiguous` with the candidates.

## Read (no plan, no approval)

```bash
keel get projects                                 # projects and how many services each has
keel get services [filter]                        # apps, Composes and databases with environment and status
keel get service shop/production/api              # server, source, image, env keys, domains; keel scope and version
keel get service shop/production/api --raw        # full API response, redacted
keel get env shop/production/api                  # keys and value lengths, never values
keel get compose --service shop/production/api --show-compose   # definition without environment or secret blocks
keel get mounts shop/production/api
keel get domains shop/production/api              # only Dokploy's registry (not Traefik-label routes)
keel get deployments shop/production/api --limit 15
keel get logs shop/production/api -f              # live logs, redacted
keel get logs shop/production/api --container web --since 10m --search error
keel get deploy-log shop/production/api [--deployment <id>]   # build/deploy log, redacted
keel get servers · keel get server --id <id> · keel get server-services --id <id>
keel get containers [--server-id <id>]
keel get destinations                             # backup destinations (S3 and compatible), no credentials
keel get backups shop/production/db
keel get raw <procedure> --param k=v              # any read procedure, redacted (*.readLogs is refused: use get logs)
keel api [filter]                                 # reads this panel answers and mutations the CLI can plan
```

For a database, `get service` shows host, port, database, user, image and limits (password redacted). `get deploy-log` on a database falls back to the service's logs. `--container` is required for a multi-container Compose.

`keel get env <svc> --write-to /abs/new/path` saves the real block to a new owner-only file. Use it with care and never to move a value to another service: that's what `env-copy` is for.

## Compare variables: `keel env diff`

```bash
keel env diff shop/staging/api shop/production/api
keel env diff shop/staging/api shop/production/api --key STRIPE_KEY --key JWT_KEY
keel env diff shop/production/api shop/production/api --target-b acme/dr   # B on another Dokploy
```

Compares two services' envs **without showing values**: each value is hashed in memory and only hashes are compared. It returns:

| Field | Meaning |
| --- | --- |
| `equal` | `true` when both envs are equal (or, with `--key`, when those keys exist in both with the same value) |
| `only_in_a` / `only_in_b` | Keys only A or only B has |
| `different_value` | Keys in both with a different value |
| `same_value` | Keys in both with the same value |
| `missing_in_both` | With `--key`: keys neither has |

`--key` (repeatable) limits the comparison to those keys; `--target-b org/instance` reads B from another Dokploy instance. It is how you confirm, after an `env-copy`, that the copy matches.

## Change: plan → approval → apply

```bash
keel plan env-patch shop/production/api --set SENTRY_DSN --unset OLD_FLAG --redeploy
# prints plan_id, operation, changes, target, keel, warnings, expires_at and approval_token_sha256
keel apply --plan <plan_id> --approve <approval_token_sha256>
```

1. **`plan`** validates, resolves names to ids and stores a plan that expires. It prints `plan_id`, `operation`, `changes`, `target` (the instance), `keel` (the keel-rule note), `warnings`, `expires_at` and `approval_token_sha256`.
2. **A person reviews** the summary and the target, and approves.
3. **`apply`** runs that plan once against the instance stored in the plan.

Instances with `DOKPLOY_APPROVAL=terminal` also require a person to retype the plan's short id at a real terminal (`terminal_approval_required` without one).

```bash
keel plan list                      # pending plans with target and expiry
keel plan show <plan_id>            # a plan again, with its approval token
keel plan prune                     # removes expired plans (local)
keel plan prune --all [-y]          # pending ones too; backups and audit are kept
```

If the remote changed after planning, `apply` refuses with `drift`: read again, plan again and ask for approval again.

## Environment variables

### `env-patch`: change some keys

```bash
keel plan env-patch shop/production/api --set STRIPE_KEY --redeploy        # prompts for the value without echo
keel plan env-patch shop/production/api --set-from-file TLS_KEY=/abs/path/tls.key
keel plan env-patch shop/production/api --unset OLD_FLAG
printf '%s' 'debug' | keel plan env-patch shop/production/api --set LOG_LEVEL   # a non-secret value on stdin
```

`--set` values come, in order, from `$KEEL_SET_<KEY>` in the `keel` process, a hidden prompt (terminal only) or stdin (only with a single `--set`). **Never from an argument.** Empty values are refused; remove a key with `--unset` (fails if it doesn't exist). The summary lists keys added, changed or removed, their lengths and where each value came from (`value_sources`).

### `env-set`: replace the whole env

```bash
keel plan env-set shop/production/api --file /abs/path/new.env --redeploy
```

### `env-copy`: copy a secret from one service to another

```bash
keel plan env-copy --from shop/staging/api --to shop/production/api --key STRIPE_KEY
keel plan env-copy --from shop/staging/auth --to shop/production/api --key RSA_PRIVATE:JWT_KEY --overwrite --redeploy
keel plan env-copy --from shop/production/api --from-target acme/legacy --to shop/production/api --key STRIPE_KEY
```

Copies sensitive variables (API keys, secrets, RSA keys) **without the value passing through the terminal, arguments, stdout or an agent**: keel reads it from Dokploy, stores it as-is in the plan and writes it to the destination on apply.

| Option | What it does |
| --- | --- |
| `--key KEY` | Copies that key under the same name; repeatable |
| `--key SRC:DEST` | Copies it under another name |
| `--overwrite` | Required when the destination already has the key **with another value**; with the same value it is left alone |
| `--from-target org/instance` | Reads the source from another Dokploy instance |
| `--redeploy` | Redeploys the destination in the same plan |
| `--not-keel-managed` | See the keel rule |

The summary includes `copied_from`, the keys added or changed and their lengths. After applying, check it:

```bash
keel env diff shop/staging/api shop/production/api --key STRIPE_KEY    # equal: true
```

Don't use `get env --write-to` plus `env-patch` to copy a value: it would pass through a file someone handles.

### `env-restore`: undo an env change

Every env plan first saves a local backup of the current env (listed without values).

```bash
keel get env-backups shop/production/api
keel plan env-restore shop/production/api --backup <timestamp or prefix> --redeploy
```

Env, Compose and mount changes take effect on the next deploy; with `--redeploy` that deploy is part of the plan.

## Compose

```bash
keel get compose --service shop/production/web --write-to /abs/path/compose.yaml   # the file must not exist yet
# edit the file (it may contain secrets: don't print it)
keel compose diff shop/production/web --file /abs/path/compose.yaml    # sanitized diff
keel plan compose-update --service shop/production/web --file /abs/path/compose.yaml --redeploy
keel plan compose-create --environment shop/production --name docs --file compose.yaml [--server <id or name>]
keel plan compose-settings shop/production/docs --source-type raw --name docs --description "…"
```

`compose diff` and the `compose-update` summary hide environment and secrets as `[REDACTED]`. If a keel scope's image stops using the tag variable, the plan warns: keel could no longer deploy it.

Local copy of a Compose: `keel backup compose --compose-id <id> --version <label> [--commit]` saves it into an existing checkout (checking its origin and branch); it never pushes. Not for Composes with secrets written in the file.

## Mounts

```bash
keel plan mount-create shop/production/api --type volume --mount-path /data --volume-name api-data
keel plan mount-create shop/production/api --type bind --mount-path /certs --host-path /etc/certs
keel plan mount-create shop/production/api --type file --mount-path /app/config.json --file ./config.json --redeploy
```

## Databases and backups

```bash
keel plan postgres-create --environment-id <id> --name db --database-name shop --database-user shop --password-env SHOP_DB_PASSWORD
keel plan mongo-create --environment shop/production --name mongo --database-user shop --password-env MONGO_PASSWORD --docker-image mongo:8
keel plan deploy shop/production/db         # after creating it
keel get destinations
keel plan backup-create shop/production/db --database shop --destination <id or name> \
  --schedule "30 3 * * *" --prefix shop/ --keep-latest-count 7
```

The password is read from the named environment variable (`--password-env`) **only at apply time**; it never goes into the plan or onto the command line.

## Service actions

```bash
keel plan deploy|redeploy|start|stop shop/production/worker
keel plan raw-post <procedure> --body-file body.json   # only procedures in security.raw_post_allowlist; deletes always refused
```

## The keel rule (`keel_managed`)

A Dokploy service that is a **keel scope** deploys only through keel. That way no deploy skips CI or leaves `keel scopes` and `keel rollback` out of date.

- `keel plan deploy|redeploy` on a keel scope → `keel_managed` (25). Use `keel deploy -s <scope> -v <version>` or `keel rollback -s <scope>`.
- An env plan may not change or remove a Compose scope's tag variable (`DOCKER_TAG` unless the scope names another) → `keel_managed`.
- `compose-update` on a scope warns if the image stops using the tag variable. Treat it as a blocker.
- In a keel app's repo, if the server can't be asked → `keel_unreachable` (26).
- Outside a keel app's repo, the plan only notes "no verificado con keel" (not verified with keel).

`--not-keel-managed` lets a plan through when keel can't be asked and a person confirms the service is not a scope; it is noted in the summary. **It does not lift `keel_managed`.**

## Local files

Plans, env backups and `audit.jsonl` live in the state directory (`--state-dir`), owner-only. Don't read or share instance or plan files: they hold credentials and env values.
