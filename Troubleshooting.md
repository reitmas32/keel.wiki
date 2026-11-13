Español: [[Solución de problemas|Solucion-de-problemas]]

# Troubleshooting

## First steps

```bash
keel context      # which org, app and Dokploy instance does this folder point to?
keel whoami       # who am I to keel, with what role?
keel doctor       # keel API and Dokploy: exits 0, 10 (network) or 2 (configuration or key)
keel init --check # is the repo linked properly?
```

## Errors and exit codes

With `--json`, or whenever output is not a terminal, a failure prints one JSON object and the process exits with its kind's code:

```json
{"ok": false, "error": {"kind": "service_ambiguous", "exit_code": 5,
  "message": "…", "details": {"candidates": ["shop/staging/api", "shop/production/api"]}}}
```

In scripts, branch on `kind`, not on the message (often in Spanish). `details` is structured and may be absent.

| kind | exit | What to do |
| --- | --- | --- |
| `error` | 1 | Read the message |
| `config` | 2 | Missing login, org or Dokploy key: `keel login`, `keel config check`, `keel config migrate` |
| `target_unmapped` / `target_ambiguous` / `target_unknown` | 3 | No instance (or several) for this folder, or `--target` doesn't exist: `keel targets`, then pick with `--target org/instance` |
| `service_not_found` | 4 | `keel get services <part of the name>`; for scopes, `keel scopes` |
| `service_ambiguous` | 5 | Use the full `project/environment/name` from `details.candidates`; for Compose logs, `--container` |
| `network` | 10 | DNS, connection or timeout. `keel doctor`; a private panel that doesn't resolve usually means the VPN is off |
| `auth` | 11 | Dokploy or keel rejected the credential: renew it in the instance file or with `keel login` |
| `api` | 12 | Dokploy answered with another error. A 404 on a procedure usually means this Dokploy version lacks it: `keel api` |
| `refused` | 20 | Policy said no (a delete, a procedure outside the allowlist, `--unset` of a missing key, an empty value…) |
| `terminal_approval_required` | 21 | The instance requires approval at a terminal: run the `keel apply --plan … --approve …` yourself |
| `approval_mismatch` | 22 | The token isn't that plan's: `keel plan show <plan_id>` |
| `plan_unavailable` | 23 | Expired, already applied or unknown: plan again and approve again |
| `drift` | 24 | The remote changed after the plan: read, plan and approve again |
| `keel_managed` | 25 | The service is a keel scope: `keel deploy -s <scope> -v …` or `keel rollback` |
| `keel_unreachable` | 26 | In an app's repo, keel couldn't be asked whether the service is a scope: `keel doctor` |
| `git_state` | 27 | `create-version` won't tag: origin of another org, branch out of sync, existing tag or non-semver version |
| `ci_failed` | 28 | A deploy followed with `--wait` ended in `ci_failed`, `deploy_failed` or `expired` |
| `unauthorized` | 29 | keel rejected the personal token or requires one: create one under **Tokens de API** and run `keel login` |
| `cancelled` | 30 | Someone said no, or waiting was interrupted; the deploy may still be running: `keel deploys <id>` |
| `locked` | 31 | The scope is locked: the message says who, when and why |
| `missing_input` | 32 | An option is missing and there's no terminal to ask (`-s`, `-v`/`-r`/`-l`, `-y`, `-m`, `--org`…) |
| `forbidden` | 33 | Your role doesn't allow that action on that app or scope: `keel whoami`; an admin grants access |

`keel init --check` exits 2 when something is missing.

## Common cases

### A deploy sits in `waiting_ci` and ends `expired`

CI never reported to keel. Check in order:

1. Did the workflow run for that tag? `keel versions` shows its CI status.
2. Does the workflow have a job calling `/ci-result` with `if: always()`? (`notify-keel` in the template.)
3. Can GitHub's runners **reach** the `KEEL_API_URL` URL? With GitHub-hosted runners an internal domain (`.internal`, behind a VPN) won't work. `keel init` warns with ▲. Options:
   - a public gateway in front of `/ci-result`: `keel init --ci-api-url https://gateway.example.com/keel/api` (or `keel login --ci-api-url` for the whole org);
   - self-hosted runners inside the network.
4. Does the secret (`DEPLOY_API_TOKEN` or the `--secret` one) hold the current CI token? If it was rotated in the admin, update it, or use `keel init --rotate-token`.

If the repo already has `KEEL_API_URL`, `keel init` keeps it: pass `--ci-api-url` to change it.

### `keel init` only audits and doesn't create the app

Your keel server is older than v0.8.0: creating apps, scopes and tokens from the CLI needs v0.8.0 or later. Upgrade the image by bumping the pinned tag in the Dokploy compose (see [[Deploying the Server|Deploying-the-Server]]) or create the app in the admin.

### `keel init` stops before creating anything

`gh` is missing or logged out. That's on purpose: the CI token is shown only once and would have nowhere to go. Install `gh` and run `gh auth login`.

### `keel init` doesn't write `keel-release.yml`

The repo already has a release workflow that reports to keel (calls `/ci-result` or has a `notify-keel` job). That's correct; `--workflow` writes it anyway if you really want two.

### `keel_managed` when planning a deploy or an env change

The Dokploy service is a keel scope. Deploy with `keel deploy -s <scope> -v <version>` (also to redeploy the current version) or `keel rollback -s <scope>`. If it was an env plan touching the tag variable (`DOCKER_TAG`), drop that key: the version only changes with `keel deploy`. `--not-keel-managed` does **not** lift this rule.

### `drift` on apply

The remote env or Compose changed after the plan was made. Read again (`keel get env`, `keel get compose`), redo the change on the new state, plan and ask for approval again. Never apply a new plan without showing it.

### `terminal_approval_required`

The instance has `DOKPLOY_APPROVAL=terminal`: a person must apply from a real terminal, retyping the plan's short id. If an agent prepared the plan, the person runs:

```bash
keel apply --plan <plan_id> --approve <approval_token_sha256>
```

### `keel_unreachable`

In an app's repo, keel couldn't answer whether the service is a scope (server down, unreachable, or older than v0.5.0). Run `keel doctor`. Only if a person confirms the service is not a scope, repeat the plan with `--not-keel-managed`.

### `deploy_failed`

CI passed but Dokploy failed:

```bash
keel deploys <id> --log            # timeline + Dokploy's deploy log, redacted
keel logs -s <scope> --since 15m
```

For an Application scope, check the provider is Docker; for a Compose, that the image uses the tag variable and that variable exists in its Environment.

### A log shows something that looks like a credential

Redaction is best effort. Don't copy the line: report the service and the line to whoever owns it.

## Security, once more

> - Tokens never go on the command line: `keel login` asks for them without echo.
> - Values are never printed: use `get env` (keys and lengths), `env diff` (hashes) and `env-copy`.
> - Plans are approved by a person; don't retry a refusal by looking for another way around it.
