Español: [[Versiones y deploys|Versiones-y-deploys]]

# Versions and Deploys

These commands go through the keel server. Run them from the repo's folder: the folder decides the app. Every command that picks a scope takes `-s/--scope` (`--service` still works as a hidden alias for scripts written before keel-cli 0.3.0).

## Create a version

```bash
keel create-version v1.4.0                 # validates and pushes the tag (from any branch)
keel create-version v1.4.0 -d stg          # also requests the deploy of that same version to stg
keel create-version v1.4.0 -d stg --wait   # and follows it to the end
```

`create-version` works **from any branch**: CI runs on the tag. It stops without creating anything (`git_state`, exit 27) when:

- the repo's `origin` doesn't belong to the active organization,
- the local branch and its remote don't point to the same commit (ahead, behind, diverged, or never pushed),
- the tag already exists remotely or locally,
- the version isn't `v`-prefixed semver (`v1.4.0`, `v2.0.0-rc.1`),
- with `-d <scope>`, the app has no such scope (checked before the tag is created).

Once the tag is pushed, it registers it in keel as pending, with its branch and who created it (git `user.name` and `user.email`). To create and deploy without racing other people, use `create-version -d`: it deploys exactly the version you just created.

## List versions

```bash
keel versions          # 20 by default
keel versions -n 50    # up to 200
```

```text
  VERSIÓN   RAMA           CREADA POR   CREADA      CI           DURACIÓN DEL CI
  v1.1.0    main           Bruno        hoy 16:35   ✖ CI falló   12s
            └ https://github.com/acme/shop/actions/runs/102
  v1.0.0    hotfix/login   Ana          hoy 16:35   ✔ CI ok      26s
  2 versiones · última lista para desplegar: v1.0.0
```

(The CLI's table output is in Spanish; `--json` gives the raw data.) CI states: running, passed, failed, cancelled, or no CI result when it did not report within `KEEL_CI_EXPIRY_MINUTES`. Versions that didn't pass show their run link.

## Deploy

```bash
keel deploy -s prod -v v1.4.0            # an exact version
keel deploy -s prod -r                   # the highest whose CI passed (--latest-ready)
keel deploy -s stg -l                    # the highest tag regardless of CI (--latest)
keel deploy -s prod -v v1.4.0 --wait     # wait for the end; exits 28 on failure
keel deploy -s prod -v v1.4.0 --rollback-on-failure   # if Dokploy fails, go back to the previous version
```

| Option | Version | Use it for |
| --- | --- | --- |
| `-v v1.4.0` | that one | the safest: doesn't depend on what else was published |
| `-r` (`--latest-ready`) | the highest whose CI passed | production and rollbacks |
| `-l` (`--latest`) | the highest semver tag, whatever its CI | trying the latest on staging |

Before requesting the deploy, keel says which version it picked, who created it and how its CI is doing. With `-l`, if someone else created the version it asks first; without a terminal it only warns. Prefer `-v` for production.

The server waits for CI: the deploy goes `waiting_ci → ci_passed → deploying → deployed`, or ends in `ci_failed`, `deploy_failed` or `expired`. `--rollback-on-failure` implies `--wait`; if the deploy ends in `deploy_failed`, it deploys the previous version again. It still exits 28, and the error carries both deploys (`details.deploy` and `details.rollback`).

What keel does on Dokploy on `deployed`: for an Application it sets the image to `…:<tag>`; for a Compose it sets the tag variable (`DOCKER_TAG` unless the scope names another) in its Environment and redeploys. See [[Linking a Repo|Linking-a-Repo]].

> To redeploy a scope at the version it already runs, use `keel deploy -s <scope> -v <current-version>`, never a redeploy from Dokploy.

## Promote

```bash
keel changes -s prod -v v1.4.0           # which commits and PRs prod would get
keel promote --from stg --to prod
keel promote --from stg --to prod -y --rollback-on-failure   # without a terminal, -y is required
```

`promote` deploys to `--to` exactly the tag and commit that `--from` runs. It refuses when `--from` has nothing deployed, `--to` is locked, or already runs that version (unless `--force`). It accepts `--wait` and `--rollback-on-failure`.

## See what changes

```bash
keel changes -s prod                  # between what is deployed and the newest semver tag
keel changes -s prod -v v1.4.0        # or a given version
```

Lists commits with their PR numbers; `removed` lists the commits a rollback would take out. It fetches tags first.

## Roll back

```bash
keel rollback -s prod                 # to the previous version that reached deployed in that scope
keel rollback -s prod --to v1.2.0     # to a given earlier version that was deployed there
keel rollback -s prod -y --wait       # without a terminal, -y is required
```

Redeploys the previous version that reached `deployed` in that scope, skipping failures, with the same commit. It asks for confirmation and won't start while a deploy of that scope is in progress. A second `rollback` undoes the first.

## Lock and unlock

```bash
keel lock -s prod -m "incident 4521"
keel unlock -s prod
```

While a scope is locked, keel refuses its deploys, promotes and rollbacks with `locked` (exit 31). `keel scopes` and `keel status` show 🔒, who locked it, when and why. Locking and unlocking require the `maintainer` role. A lock is meant to be respected: only the right person decides to `keel unlock`.

## Status, scopes and deploys

```bash
keel status                    # each scope with its current version and last deploy, the newest version and its CI, and Dokploy status
keel scopes                    # the app's scopes: Dokploy service, type, current version, last deploy, 🔒
keel deploys                   # the app's deploys, newest first
keel deploys -s staging -n 50  # one scope, up to 50
keel deploys d3f1              # detail and timeline (id or its prefix)
keel deploys d3f1 --log        # plus Dokploy's build/deploy log, redacted
```

```text
  SCOPE   DOKPLOY                     TIPO      VERSIÓN ACTUAL   ÚLTIMO DEPLOY
  prod    shop/production/api         Compose   v0.1.2           ✔ hoy 15:59 · 1m 02s
  stg     shop/staging/api            Compose   v0.1.3           ✖ v0.1.4 falló el CI · hoy 15:11
                                                                 └ El CI de v0.1.4 terminó con failure.
  2 scopes · despliega con `keel deploy -s <scope> -v <versión>`
```

```text
  VERSIÓN   SCOPE        ESTADO              PEDIDO      TERMINÓ     DURACIÓN   ID
  v1.5.0    staging      ◌ esperando CI      hoy 15:28   —           14s…       511db4d8
  v1.4.0    staging      ✔ desplegado        hoy 15:27   hoy 15:27   9s         2cf61934
  v1.3.1    production   ✖ falló el deploy   hoy 15:27   hoy 15:27   6s         06e41709
            └ Dokploy respondió 404 en /api/application.one: …
```

A scope's current version is that of its last successful deploy. `--log` needs the Dokploy API key (see [[Installation]]).

`keel deploys` lists deploys that went through keel; `keel get deployments <service>` lists Dokploy's own deployments, including any made outside keel.

## Logs of a scope

```bash
keel logs -s prod                         # last 200 lines, redacted
keel logs -s prod -f                      # follow until Ctrl-C
keel logs -s prod --since 15m --search error
keel logs -s prod --container web         # one container of a multi-container Compose
```

`--since` takes `all`, `30s`, `10m`, `1h`, `2d`; `--tail` changes the number of lines. Needs the Dokploy API key.

## Required roles

| Action | Minimum role |
| --- | --- |
| See versions, scopes, deploys, status | `viewer` |
| `create-version` | `publisher` |
| `deploy`, `promote`, `rollback` | `deployer` |
| `lock`, `unlock` | `maintainer` |

Roles can differ per app and scope. `keel whoami` shows yours. See [[Admin and Roles|Admin-and-Roles]].

## In scripts and agents

Without a terminal keel doesn't ask: always pass `-s` and `-v` (or `-r`), `-y` for an approved rollback or promote, `-m` for `lock`, and `--json` to parse output. Errors come out as JSON with a `kind` and a stable exit code (see [[Troubleshooting]]).
