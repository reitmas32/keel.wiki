Español: [[Instalación|Instalacion]]

# Installation

The `keel` CLI is a single (Rust) binary for Linux, macOS and Windows, on x86_64 and arm64. It only needs `git`; `keel init` also needs [`gh`](https://cli.github.com), logged in.

## Install the CLI

```bash
# Linux and macOS (installs to ~/.local/bin; KEEL_INSTALL_DIR for elsewhere)
curl -fsSL https://github.com/reitmas32/keel/releases/latest/download/install.sh | sh
```

```powershell
# Windows (installs to %LOCALAPPDATA%\keel\bin and adds it to the user PATH)
irm https://github.com/reitmas32/keel/releases/latest/download/install.ps1 | iex
```

With a package manager:

```bash
# Homebrew (macOS and Linux), once the reitmas32/homebrew-tap tap exists
brew install reitmas32/tap/keel
```

```powershell
# Scoop (Windows)
scoop install https://github.com/reitmas32/keel/releases/latest/download/keel.json
```

Both scripts check the binary against the release's `SHA256SUMS`. Every release also attaches the formula (`keel.rb`) and the Scoop manifest (`keel.json`).

### Manual install

Download your platform's binary from the [latest release](https://github.com/reitmas32/keel/releases/latest) and verify it:

| Platform | Asset |
| --- | --- |
| Linux x86_64 / arm64 | `keel-x86_64-unknown-linux-musl` / `keel-aarch64-unknown-linux-musl` |
| macOS Intel / Apple silicon | `keel-x86_64-apple-darwin` / `keel-aarch64-apple-darwin` |
| Windows x86_64 / arm64 | `keel-x86_64-pc-windows-msvc.exe` / `keel-aarch64-pc-windows-msvc.exe` |

```bash
base=https://github.com/reitmas32/keel/releases/latest/download
asset=keel-aarch64-apple-darwin
curl -fsSLO "$base/$asset" && curl -fsSLO "$base/SHA256SUMS"
grep " $asset\$" SHA256SUMS | shasum -a 256 -c -     # sha256sum -c on Linux
install -m 755 "$asset" ~/.local/bin/keel
```

You can also build it from a clone of the repo with `cargo install --path apps/cli`.

> The TypeScript CLI (`keel-cli.tgz` via npm) is retired. The `~/.keel` configuration (orgs and the active org) keeps working as before.

## Connect an organization

Each GitHub organization has its own keel server. `keel login` saves the organization, its API URL and your personal token, and makes it active:

```bash
keel login --org github.com:<org> --api-url https://keel.example.com/api
```

- At a terminal, `keel login` with no options asks for the organization and the URL.
- The personal token (`keel_pat_…`) is created in the admin under **Tokens de API** (see [[Admin and Roles|Admin-and-Roles]]). `keel login` **asks for it without echo** and checks it against the server before saving it (`unauthorized` if rejected).
- **Don't put the token on the command line.** `--token` exists, but it ends up in your shell history; let `keel login` prompt for it, or export it as `KEEL_TOKEN` for a single command. `--token ""` forgets the saved token.
- `--ci-api-url <url>` saves, for the whole organization, the API URL GitHub's runners reach, when it differs from `--api-url` (for example a public gateway in front of an internal keel). `keel init` uses it for each repo's `KEEL_API_URL` variable. An empty value (`--ci-api-url ""`) clears it. See [[Linking a Repo|Linking-a-Repo]].

```bash
keel login --org github.com:acme --api-url https://keel.acme.internal/api \
  --ci-api-url https://gateway.example.com/keel/api
```

When the server sets `KEEL_API_AUTH=required`, every keel command needs a token and each deploy records who requested it.

### Several organizations

```bash
keel use                              # pick the active organization (asks at a terminal)
keel use github.com:acme              # switch directly
keel --org github.com:other versions  # just for this command (or KEEL_ORG)
```

Configuration lives in `~/.keel`:

```text
~/.keel/
├── current                         active organization
├── github.com:acme/config.json     { "org", "apiUrl", "token"? }  chmod 600
└── dokploy/                        optional, chmod 700 (see below)
```

On Windows the folders are named `github.com_<org>` (`:` is not valid in a file name).

## Check where you are

```bash
keel context      # (alias: keel remote) org and app for this folder; Dokploy instance and why it was chosen
keel whoami       # name, email, role, grants per app and scope, the token's role cap
keel doctor       # keel API and Dokploy (DNS, panel, key, version); exits 0, 10 (network) or 2 (config)
```

## Dokploy access (optional)

Version and deploy commands only need the keel server. Operating Dokploy directly (`get`, `plan`, `apply`, `backup`, `keel logs`, `keel deploys --log`) needs your Dokploy API key, in one file per instance:

```text
~/.keel/dokploy/
├── config.toml                 [security]: allow_http, log_tail_max, raw_post_allowlist, plan_ttl_seconds
└── instances/<org>.env         chmod 600: DOKPLOY_URL, DOKPLOY_API_KEY, DOKPLOY_PATHS, DOKPLOY_APPROVAL…
```

`DOKPLOY_PATHS` maps folders to the instance, so a repo picks its Dokploy on its own. The person edits these files; never paste them into a chat or show them to an agent.

```bash
keel config check               # validates the configuration without reading credentials
keel targets                    # instances, their folders, approval mode and the default
keel config migrate --dry-run   # coming from dokploy-agent: ~/.config/dokploy-agent → ~/.keel/dokploy
keel config migrate
```

See [[Operating Dokploy|Operating-Dokploy]] for how the instance is chosen.

## Update

```bash
keel update           # replaces the binary with the latest release, verified against SHA256SUMS
keel update --check   # only reports whether a new version exists
keel --version
```

`keel update` reads GitHub with `KEEL_GITHUB_TOKEN`, `GITHUB_TOKEN`, `GH_TOKEN` or `gh auth token`, in that order.

## Shell completion

```bash
keel completions zsh > ~/.zfunc/_keel     # bash, zsh, fish, powershell, elvish
```

## Global options

| Option | Purpose |
| --- | --- |
| `--json` | JSON output, errors included. Without a terminal errors are already JSON |
| `--org <github.com:org>` · `KEEL_ORG` | An organization other than the active one |
| `--target <org/instance>` · `KEEL_TARGET` | Dokploy instance |
| `--config <path>` · `KEEL_CONFIG` | Another Dokploy `config.toml` |
| `--state-dir <abs path>` | Where plans, env backups and `audit.jsonl` live |
| `KEEL_TOKEN` | Personal token for this command |

Without a terminal (a script, an agent) keel does not ask: pass what it would normally prompt for (`-s`, `-v`/`-r`/`-l`, `-y`, `-m`, `--org`, `--api-url`) or it fails with `missing_input` (32).
