Español: [[Vincular un repo|Vincular-un-repo]]

# Linking a Repo

Linking a repo means creating an **app** in keel and adding its **scopes**: the deploy targets (`prod`, `stg`…), each pointing to a Dokploy service (an Application or a Compose). On GitHub, the repo also needs a secret with the app's CI token, the `KEEL_API_URL` variable, and a workflow that reports the CI result to keel.

## With `keel init` (recommended)

From the repo's folder, with [`gh`](https://cli.github.com) installed and logged in, and after `keel login`:

```bash
keel init --scope prod=<dokploy-id-or-url> --scope stg=<dokploy-id-or-url> --pr
```

`keel init` does everything end to end and **is safe to re-run**: whatever is already in place is skipped.

1. **Creates the app** in keel (needs the `admin` role; without a terminal, pass `-y`).
2. **Adds the scopes.** `--scope alias=<id|url>` is repeatable; an existing alias is skipped. At a terminal, without `--scope`, it lets you pick from Dokploy's services. For a Compose, `--tag-variable alias=VARIABLE` names the tag variable (default `DOCKER_TAG`).
3. **Stores the app's CI token** as a repo secret through `gh`'s stdin: it is **never printed** (not on the terminal, not in JSON, not in a conversation). The secret is `DEPLOY_API_TOKEN`; `--secret <NAME>` uses another one (letters, digits and `_`, not starting with `GITHUB_`).
4. **Sets the `KEEL_API_URL` variable** to the API URL GitHub's runners reach (see below).
5. **Writes `.github/workflows/keel-release.yml`** and, with `--pr`, opens a PR from branch `keel/init`. If the repo already has a release workflow that reports to keel, it doesn't (see below).
6. **Checks everything** and warns (▲) when GitHub can't reach your keel, for example a `.internal` domain behind a VPN.

### Options

| Option | What it does |
| --- | --- |
| `-y`, `--yes` | Don't ask before creating the app or rotating its token (required without a terminal) |
| `--scope ALIAS=ID\|URL` | Adds a scope; repeatable |
| `--tag-variable ALIAS=VARIABLE` | Tag variable of a Compose scope (default `DOCKER_TAG`) |
| `--secret <NAME>` | GitHub secret for the CI token (default `DEPLOY_API_TOKEN`) |
| `--ci-api-url <url>` | Value for `KEEL_API_URL`; replaces whatever the repo has |
| `--workflow` | Writes `keel-release.yml` even if the repo already has a workflow that reports to keel |
| `--force` | Replaces `keel-release.yml` even if it was customized |
| `--pr` | Opens a PR with the workflow from branch `keel/init` |
| `--rotate-token` | Rotates an existing app's CI token and replaces the secret in the same step |
| `--check` | Audit only; creates and changes nothing. Exits 2 if something is missing |
| `--no-github` | Skips GitHub (secret, variable and PR) |
| `--show-token` | With `--no-github`, shows the CI token **once** on the terminal |

```bash
keel init -y --scope prod=<compose-id> --scope stg=<dokploy-url>
keel init -y --ci-api-url https://gateway.example.com/keel/api --secret DEPLOY_API_TOKEN
keel init --rotate-token
keel init --pr
keel init --check --json
```

> **Security.** The CI token only goes through `gh`'s stdin, never through arguments or output. Without `gh` (or logged out), `keel init` **stops before creating anything**: the token is shown only once and would have nowhere to go. `--no-github --show-token` is the only way to see it, and it is for a person at their own terminal, never for an agent or a CI log. `--rotate-token` invalidates the token CI is using right now.

### `KEEL_API_URL`: the URL runners reach

The repo's `KEEL_API_URL` variable is the keel API URL **as seen from GitHub's runners**, which may differ from the one you use. `keel init` picks its value like this:

1. `--ci-api-url <url>` when given: **replaces** whatever the repo has.
2. Otherwise it **keeps the repo's existing value**; an internal keel URL does not "fix" it.
3. If the repo has none, it uses the URL saved with `keel login --ci-api-url` for the whole organization.
4. Failing that, the API URL from `keel login`.

Typical case: keel runs on an internal network and a public gateway forwards `/ci-result`.

```bash
# once, for the whole org
keel login --org github.com:acme --api-url https://keel.acme.internal/api \
  --ci-api-url https://gateway.example.com/keel/api

# in each repo: takes the gateway URL if the repo has no KEEL_API_URL yet
keel init -y --scope prod=<dokploy-id>
```

### A release workflow of your own

If the repo already has a release workflow that reports to keel (calls `/ci-result` or has a `notify-keel` job, e.g. in `.github/workflows/main.yml`), `keel init` **does not write** `keel-release.yml`: yours already does the job. `--workflow` writes it anyway, but then two workflows would report the same tag; use it only if you really mean it.

### Older servers

Creating the app and its scopes and rotating its token from the CLI needs keel server **v0.8.0 or later**. With an older one, `keel init` only audits and the app is created in the admin. See [[Deploying the Server|Deploying-the-Server]] to upgrade.

## From the admin

1. Sign in to the admin (`https://keel.example.com/`) as an admin.
2. **Apps → Nueva app**: paste the GitHub repo URL. Copy the CI token it shows: **it is shown only once**.
3. In the app, **add its scopes**: the name (what you pick in `keel deploy -s`, e.g. `prod`) and the service URL copied from the Dokploy dashboard (`…/services/application/<id>` or `…/services/compose/<id>`). For a Compose you can set the tag variable; empty means `DOCKER_TAG`.
4. In the GitHub repo (Settings → Secrets and variables → Actions):
   - Variable `KEEL_API_URL` = `https://keel.example.com/api` (or the public URL runners reach).
   - Secret `DEPLOY_API_TOKEN` = the app's CI token. Paste it straight into GitHub, not into a chat or a file in the repo.
   - Copy [`templates/github/keel-release.yml`](https://github.com/reitmas32/keel/blob/main/templates/github/keel-release.yml) to `.github/workflows/` and replace the `Test` step with your tests.

In the app's **Configuración** (settings) page, a maintainer can generate a new CI token (see [[Admin and Roles|Admin-and-Roles]]).

## Prepare each scope's Dokploy service

| Type | Requirement | What keel does when deploying `v1.4.0` |
| --- | --- | --- |
| Application | **Docker** provider with image `<registry>/<owner>/<repo>:<some tag>` | Sets the image to `…:v1.4.0` and deploys (keeps registry user and token) |
| Compose | The image uses the tag variable (`image: ${DOCKER_IMAGE}:${DOCKER_TAG}`) and that variable is in the Environment | Sets `DOCKER_TAG=v1.4.0` in the Environment, leaving the rest alone, and redeploys |

In a Compose, every service using that variable is updated together. If the variable is not defined in the Environment, keel does not deploy and marks the deploy as failed with the reason.

## The `keel-release.yml` workflow

The template runs on every `v*.*.*` tag (from any branch) and has two jobs:

- **`build`**: tests (replace the `Test` step), builds and pushes the image to `ghcr.io/<owner>/<repo>:<tag>`.
- **`notify-keel`**: **always** runs (`if: always()`), even when `build` fails, so keel marks the deploy as failed instead of waiting until `expired`. It sends `POST ${KEEL_API_URL}/ci-result` with `Authorization: Bearer ${DEPLOY_API_TOKEN}` and the repo, commit, tag, status (`success`, `failure` or `cancelled`) and run link, with retries.

Permissions: `contents: read` and `packages: write`.

## Check the result

```bash
keel init --check     # exits 0 when everything is in place, 2 when something is missing
keel scopes           # the app's scopes and each one's Dokploy service
keel context          # org, app and Dokploy instance for this folder
```

If `keel init` warns that GitHub can't reach the API, deploys will wait for a CI result that never arrives: see [[Troubleshooting]].
