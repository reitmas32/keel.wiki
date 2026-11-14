Español: [[Admin y roles|Admin-y-roles]]

# Admin and Roles

The admin is the keel server's web interface, at the root of its domain (`https://keel.example.com/`). Each person signs in with their email and password, and their role decides what they can do in the admin and with their API tokens. The admin's interface is in Spanish; section names below are given as they appear.

## First sign-in

1. Sign in **leaving the email empty** and using `KEEL_ADMIN_PASSWORD`: you are the bootstrap admin (`admin@localhost`), which also owns tokens created before roles existed. This login stays as **emergency access**.
2. In **Miembros** (members), invite each person with their role and send them the invitation link (single use, expires in 7 days). They set their password with it.
3. Everyone creates their token under **Tokens de API** and runs `keel login` in their own terminal (keel asks for the token without echo).
4. Once everyone has a token, set `KEEL_API_AUTH=required` on the server (see below).

## Signing in with Foundathyon Accounts

Since **v0.11.0**, with `ACCOUNTS_URL`, `ACCOUNTS_PUBLISHABLE_KEY` and `ACCOUNTS_APP_ID` set (the same variables Helm uses), the admin's login takes your Foundathyon Accounts account:

- **Password**: your email and your Accounts password.
- **Email code**: type your email, Accounts sends you a code and you sign in with it.

Accounts only proves who you are: your email must belong to a **keel member** who isn't disabled, and your role and grants are still keel's. An invited member becomes active with their first Accounts sign-in (their invite link stops working). keel's own password and `KEEL_ADMIN_PASSWORD` keep working as the fallback, also when Accounts doesn't answer. If your Accounts account requires a second factor (MFA), keel doesn't support it yet: sign in with your keel password.

To copy the variables from another service without seeing their values:

```bash
keel plan env-copy --from Helm/production/helm-web --to Ops/production/keel \
  --key ACCOUNTS_URL --key ACCOUNTS_PUBLISHABLE_KEY --key ACCOUNTS_APP_ID
```

## Sections

### Apps

Each app links a GitHub repo with its scopes. **Nueva app** (new app) asks for the repo URL and shows the CI token **only once** (you can also create it with `keel init`, see [[Linking a Repo|Linking-a-Repo]]). Inside an app:

| Page | What it holds |
| --- | --- |
| **Scopes** | Deploy targets: alias, Dokploy service (URL of `…/services/application/<id>` or `…/services/compose/<id>`), a Compose's tag variable, current version, lock. Adding and unlinking scopes requires `maintainer` |
| **Versiones** | The most recent versions, from `keel create-version` or from CI |
| **Deploys** | Deploy history, per scope |
| **Configuración** | Name, repo, keel API URL; the **GitHub Action** card with the `…/api/ci-result` route and the `Authorization: Bearer $DEPLOY_API_TOKEN` header; generating a new CI token; the **danger zone** to delete the app |

Unlinking a scope deletes its deploys and lock; deleting an app deletes its scopes and history. **In neither case is the Dokploy service touched.**

### Rotating the CI token

Under **Configuración → GitHub Action**, a `maintainer` of the app can generate a new CI token. The old token stops working as soon as the new one is generated, so update the repo secret right away. From the CLI, `keel init --rotate-token` does both in one step and the token is never printed:

```bash
keel init --rotate-token
```

### Members (Miembros)

Invite people, change their base role, grant permissions per repo and scope, generate a new invitation link (earlier ones stop working) and disable people (their session is closed and their tokens stop working).

### API tokens (Tokens de API)

Personal tokens (`keel_pat_…`) for the CLI. They act with your role, or with their **role cap** if you set a lower one. keel stores only their hash; the value is shown once on creation. Revoking a token cuts off the CLI that uses it.

> Use the token only in `keel login` (which asks for it without echo) or in `KEEL_TOKEN`. Don't paste it on the command line, into a chat, or into a file in the repo.

### Audit (Auditoría)

Every change made through the API or the admin: who, what, where and when. It never stores secrets.

### Confirmations

Destructive or invalidating actions (deleting an app, unlinking a scope, generating a new CI token, revoking a token, disabling a member, regenerating an invitation) are confirmed in an **in-page dialog**, not with the browser's `confirm()` window. That way they also work in embedded browsers or when the browser blocks the page's dialogs.

## Roles

Roles go from least to most; each can do everything the previous one can:

| Role | Can |
| --- | --- |
| `viewer` | see apps, their scopes, versions, deploys and locks |
| `publisher` | register versions (`keel create-version`) |
| `deployer` | deploy (`keel deploy`, `rollback`, `promote`) |
| `maintainer` | lock and unlock scopes; in the admin, add and unlink scopes and rotate the app's CI token |
| `admin` | everything: members, everyone's tokens, creating and deleting apps, audit |

### Grants per repo and scope

In **Miembros**, an admin can grant permissions with `*` patterns, e.g. repo `acme/*` and scope pattern `prod*` → `viewer`:

- they raise or lower the base role where they match;
- the most specific grant wins and, on a tie, the lowest role;
- an `admin` is never lowered.

Example: `deployer` on `stg`, `viewer` on `prod`. When the API denies something it answers `403` with the role and the action; the CLI shows it as `forbidden` (33).

```bash
keel whoami     # your role, grants per app and scope, and your token's role cap
```

## API authentication: `KEEL_API_AUTH`

| Value | Effect |
| --- | --- |
| `optional` (default) | Calls without a token act with `KEEL_ANONYMOUS_ROLE` |
| `required` | The whole API, except `/health` and `/ci-result`, needs a token; each deploy records who requested it (`requestedBy`) |

`KEEL_ANONYMOUS_ROLE` is the role of calls without a token: `none`, `viewer`, `publisher` or `deployer` (default `deployer`, as before roles existed).

> With `optional`, anyone who can reach the API can request a deploy with the anonymous role (it only runs if CI passed for that commit). **Roles only truly protect with `required`.** Switch to `required` as soon as everyone has their token.

`/ci-result` uses the app's CI token, not a personal token, which is why it stays open under `required`.
