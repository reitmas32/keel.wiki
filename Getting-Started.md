Español: [[Inicio]]

# Getting Started

keel handles versions and deploys to [Dokploy](https://dokploy.com) from the terminal, gated on GitHub CI passing.

- **keel server** (self-hosted, one instance per organization): API, admin and worker in a single image, `docker.io/getfoundathyon/keel-api` (current release **v0.11.0**). It queues each deploy, waits for the GitHub Action to report that CI passed, and then deploys the image to Dokploy.
- **`keel` CLI** (Rust, one binary for Linux, macOS and Windows): creates versions (semver tags), requests and follows deploys, and also operates Dokploy directly through plans a person approves.

## How a deploy works

```text
keel create-version v1.4.0    →  tag + push  →  GitHub Action: test, build, push ghcr.io/<owner>/<repo>:v1.4.0
keel deploy -s prod -v v1.4.0 →  POST /api/deploys          (waits in waiting_ci)
GitHub Action (last job)      →  POST /api/ci-result        (ci_passed / ci_failed)
keel worker                   →  Dokploy: image :v1.4.0 + deploy  →  deployed / deploy_failed
```

keel never polls GitHub: the only signal that CI finished is the Action's call to `/api/ci-result`. If the Action finishes before anyone runs `keel deploy`, keel already has the result stored and deploys right away.

Deploy states:

```text
waiting_ci → ci_passed → deploying → deployed
```

ending otherwise in `ci_failed` (CI failed, nothing is deployed), `deploy_failed` (CI passed but Dokploy failed) or `expired` (CI did not report within `KEEL_CI_EXPIRY_MINUTES`).

## Words keel uses

| Word | Meaning |
| --- | --- |
| **app** | A GitHub repo linked to keel. Versions, deploys and the CI token belong to an app |
| **scope** | A deploy target of the app (`prod`, `stg`…), an alias for a Dokploy Application or Compose. Picked with `-s/--scope` |
| **service** | Only things on Dokploy's side: applications, Composes and databases. A service may or may not be a keel scope |
| **plan** | A change to Dokploy that is described, validated and stored, expires, and is applied once with its approval token |

Since server v0.7.0 the server and the CLI use these same names (before, the admin called the app a "scope" and the scope a "service"). The API still accepts the old names.

## The two halves of the CLI

- **Versions and deploys** go through the keel server: `create-version`, `versions`, `deploy`, `promote`, `rollback`, `lock`/`unlock`, `scopes`, `deploys`, `changes`, `status`, `logs`. See [[Versions and Deploys|Versions-and-Deploys]].
- **Operating Dokploy** uses your own Dokploy API key: redacted reads (`get …`, `env diff`, `compose diff`) and changes only through plans (`plan …` → `apply`). See [[Operating Dokploy|Operating-Dokploy]].

## Security rules

> - **Tokens never go on the command line.** `keel login` asks for the personal token without echo (or reads `KEEL_TOKEN`); the CI token reaches the GitHub secret through `gh`'s stdin.
> - **Values are never printed.** Reads show keys and lengths, never values; logs are redacted; `env diff` compares hashes in memory; `env-copy` copies without the value passing through the terminal.
> - **Plans are approved by a person.** Every change to Dokploy is a plan that expires and is applied once with its approval token. There are no deletes.
> - **A keel scope deploys only through keel**, never through a Dokploy redeploy (`keel_managed`).

## Where to start

1. [[Deploying the Server|Deploying-the-Server]] (once per organization).
2. [[Installation]] of the CLI and `keel login`.
3. [[Linking a Repo|Linking-a-Repo]] with `keel init`.
4. [[Versions and Deploys|Versions-and-Deploys]]: `keel create-version v1.0.0 -d stg --wait`.
