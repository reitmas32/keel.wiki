Español: [[Skills para agentes|Skills-para-agentes]]

# Agent Skills

The keel repo is also a plugin marketplace for coding agents. Each skill exists once and installs into **Claude Code**, **Codex** and **GitHub Copilot**, and into any agent that reads the open [Agent Skills](https://agentskills.io) format (Cursor, Gemini CLI, OpenCode…).

## `keel-cli`

The main skill (v0.6.0). It teaches an agent to use the `keel` CLI safely:

- create versions and deploy them through keel once CI passes; promote, roll back, lock scopes;
- read versions, changes, deploys, status and redacted logs, and diagnose a failed or stuck deploy;
- change Dokploy (env, Compose, mounts, databases, backups, start/stop) **only through plans a person approves**, one at a time;
- copy secrets between services with `keel plan env-copy` and check them with `keel env diff`, never seeing the value;
- react to each error kind (`keel_managed`, `locked`, `unauthorized`, `drift`, `ci_failed`…).

### What the agent never does

- **Apply a plan without an explicit yes** from a person for that exact plan. A yes to another plan, another service or "do everything" doesn't count.
- **Create versions, deploy, promote, roll back, lock or unlock without asking** first, naming the version, the scope and what runs there now.
- **Put secrets on the command line or let them pass through itself.** For a secret it gives the person the command to run in their own terminal (keel prompts without echo), or uses `--set-from-file` without reading the file, or `env-copy` when the value already lives in another service. It never passes `--token` or uses `keel init --no-github --show-token`.
- **Work around `keel_managed` or `locked`.** A keel scope deploys with `keel deploy`; a locked scope is unlocked by a person.
- **Delete** anything, or use another channel (the Dokploy UI, `curl`, SSH).
- **Read** instance, plan or env files.

Without a terminal the CLI doesn't ask; the agent always passes the options (`-s`, `-v`, `-y` after approval, `--json`).

## Other skills in the catalog

| Skill | What it does |
| --- | --- |
| `keel-release` | Cuts a release: proposes the next semantic version from the commits, bumps the version files `.keel` lists, runs the checks and tags with `keel create-version`, asking before anything is pushed |
| `keel-setup` | Prepares or audits a repo for the release pipeline Foundathyon's libraries use (`.keel`, a Release workflow, `report-version.sh`, the `KEEL_CI_TOKEN` credential), asking before CI or secrets change |
| `keel-docs` | Writes and audits a repo's `docs/` folder following Foundathyon's documentation standard |

> `keel-setup` and `keel-docs` describe a different flow from this wiki's (a `.keel` file, `keel docs`, another secret). To link a repo to keel and Dokploy, use `keel init` and the `keel-cli` skill (see [[Linking a Repo|Linking-a-Repo]]).

## Install with keel (every agent at once)

```bash
keel skills                       # what is offered, and what is installed here
keel skills add keel-cli          # into this repo, for every agent
keel skills add keel-cli -g       # for your user, in every repo
keel skills add keel-cli --agent claude,codex
keel skills update                # bring what keel installed up to date
keel skills remove keel-cli
```

Installed into a repo, the skill is committed with the code, so teammates and cloud agents (Codex cloud tasks, the Copilot coding agent) get it too. keel writes at most two copies:

| Agent | In a repo | For your user |
| --- | --- | --- |
| Claude Code | `.claude/skills/<skill>` | `~/.claude/skills/<skill>` |
| Codex | `.agents/skills/<skill>` | `~/.agents/skills/<skill>` |
| Copilot (CLI, VS Code, coding agent) | `.agents/skills/<skill>` | `~/.agents/skills/<skill>` |

Each copy carries a `.keel-skill.json` recording its origin; keel never overwrites or removes a folder without one, since somebody wrote it by hand. keel reads the repo through the GitHub API with the same token as `keel update` (`KEEL_GITHUB_TOKEN`, `GITHUB_TOKEN`, `GH_TOKEN` or `gh auth token`). `--from ./path/to/keel` reads a local checkout, to try a skill before publishing it; `--ref <ref>` picks another branch or tag.

## Install as a plugin

The marketplace is called `keel`:

```bash
# Claude Code
claude plugin marketplace add reitmas32/keel
claude plugin install keel-cli@keel

# Copilot CLI
copilot plugin marketplace add reitmas32/keel
copilot plugin install keel-cli@keel

# Codex
codex plugin marketplace add reitmas32/keel
codex plugin add keel-cli@keel
```

These clone the repo with your own git credentials (`gh auth setup-git` sets them up). Installed as a plugin in Claude Code, the skill is invoked as `/keel-cli:keel-cli`; installed by keel, it is plain `/keel-cli`.

To offer the marketplace to everyone who opens a repo, commit this to `.claude/settings.json` (Copilot reads it too, and accepts the same keys in `.github/copilot/settings.json`):

```json
{
  "extraKnownMarketplaces": {
    "keel": { "source": { "source": "github", "repo": "reitmas32/keel" } }
  },
  "enabledPlugins": { "keel-cli@keel": true }
}
```

## Contributing a skill

Plugins live in [`plugins/`](https://github.com/reitmas32/keel/tree/main/plugins) and the catalog in `.claude-plugin/marketplace.json`. The rules are in `plugins/AGENTS.md`: one folder per skill, a name matching its folder, a description that says what it does and when to use it, and the version bumped everywhere it appears. Before opening a PR:

```bash
python3 plugins/scripts/validate.py
python3 -m unittest discover -s plugins/tests
claude plugin validate . --strict
```
