English: [[Agent Skills|Agent-Skills]]

# Skills para agentes

El repo de keel también es un marketplace de plugins para agentes de código. Cada skill existe una sola vez y se instala en **Claude Code**, **Codex** y **GitHub Copilot**, y en cualquier agente que lea el formato abierto [Agent Skills](https://agentskills.io) (Cursor, Gemini CLI, OpenCode…).

## `keel-cli`

El skill principal (v0.6.0). Le enseña a un agente a usar la CLI `keel` con seguridad:

- crear versiones y desplegarlas con keel cuando el CI pasó; promover, hacer rollback, bloquear scopes;
- leer versiones, cambios, deploys, estado y logs redactados, y diagnosticar un deploy fallido o atascado;
- cambiar Dokploy (env, Compose, mounts, bases, backups, start/stop) **solo con planes que aprueba una persona**, uno por uno;
- copiar secretos entre servicios con `keel plan env-copy` y comprobarlos con `keel env diff`, sin ver nunca el valor;
- reaccionar a cada tipo de error (`keel_managed`, `locked`, `unauthorized`, `drift`, `ci_failed`…).

### Lo que el agente nunca hace

- **Aplicar un plan sin un "sí" explícito** de una persona para ese plan exacto. Un sí a otro plan, a otro servicio o a "haz todo" no cuenta.
- **Crear versiones, desplegar, promover, hacer rollback, bloquear o desbloquear sin preguntar** primero, diciendo versión, scope y qué corre ahora.
- **Poner secretos en la línea de comandos o verlos pasar por él.** Para un secreto, le da a la persona el comando para que lo ejecute en su terminal (keel pregunta sin eco), o usa `--set-from-file` sin leer el archivo, o `env-copy` si el valor ya vive en otro servicio. Nunca pasa `--token` ni usa `keel init --no-github --show-token`.
- **Saltarse `keel_managed` o `locked`.** Un scope de keel se despliega con `keel deploy`; un scope bloqueado lo desbloquea una persona.
- **Borrar** nada, ni usar otro canal (UI de Dokploy, `curl`, SSH).
- **Leer** archivos de instancias, planes o env.

Sin terminal, la CLI no pregunta; el agente pasa siempre las opciones (`-s`, `-v`, `-y` tras la aprobación, `--json`).

## Otros skills del catálogo

| Skill | Qué hace |
| --- | --- |
| `keel-release` | Prepara una release: propone la siguiente versión semántica a partir de los commits, sube los archivos de versión que lista `.keel`, corre los checks y etiqueta con `keel create-version`, preguntando antes de publicar nada |
| `keel-setup` | Prepara o audita un repo para el pipeline de releases que usan las librerías de Foundathyon (`.keel`, workflow de Release, `report-version.sh`, credencial `KEEL_CI_TOKEN`), preguntando antes de tocar CI o secrets |
| `keel-docs` | Escribe y audita la carpeta `docs/` de un repo según el estándar de documentación de Foundathyon |

> `keel-setup` y `keel-docs` describen un flujo distinto del de esta wiki (un archivo `.keel`, `keel docs`, otro secret). Para vincular un repo a keel y Dokploy, usa `keel init` y el skill `keel-cli` (ver [[Vincular un repo|Vincular-un-repo]]).

## Instalar con keel (todos los agentes a la vez)

```bash
keel skills                       # qué se ofrece y qué está instalado aquí
keel skills add keel-cli          # en este repo, para todos los agentes
keel skills add keel-cli -g       # para tu usuario, en todos los repos
keel skills add keel-cli --agent claude,codex
keel skills update                # actualiza lo que instaló keel
keel skills remove keel-cli
```

Instalado en un repo, el skill se commitea con el código, así lo reciben también tus compañeros y los agentes en la nube (tareas de Codex en la nube, el agente de código de Copilot). keel escribe como mucho dos copias:

| Agente | En un repo | Para tu usuario |
| --- | --- | --- |
| Claude Code | `.claude/skills/<skill>` | `~/.claude/skills/<skill>` |
| Codex | `.agents/skills/<skill>` | `~/.agents/skills/<skill>` |
| Copilot (CLI, VS Code, agente de código) | `.agents/skills/<skill>` | `~/.agents/skills/<skill>` |

Cada copia lleva un `.keel-skill.json` con su origen; keel nunca sobrescribe ni borra una carpeta que no lo tenga, porque alguien la escribió a mano. keel lee el repo por la API de GitHub con el mismo token que `keel update` (`KEEL_GITHUB_TOKEN`, `GITHUB_TOKEN`, `GH_TOKEN` o `gh auth token`). `--from ./ruta/a/keel` lee un checkout local, para probar un skill antes de publicarlo; `--ref <ref>` elige otra rama o tag.

## Instalar como plugin

El marketplace se llama `keel`:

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

Estos comandos clonan el repo con tus credenciales de git (`gh auth setup-git` las configura). Instalado como plugin en Claude Code, el skill se invoca `/keel-cli:keel-cli`; instalado con keel, `/keel-cli`.

Para ofrecer el marketplace a todos los que abran un repo, commitea esto en `.claude/settings.json` (Copilot también lo lee, y acepta las mismas claves en `.github/copilot/settings.json`):

```json
{
  "extraKnownMarketplaces": {
    "keel": { "source": { "source": "github", "repo": "reitmas32/keel" } }
  },
  "enabledPlugins": { "keel-cli@keel": true }
}
```

## Contribuir un skill

Los plugins viven en [`plugins/`](https://github.com/reitmas32/keel/tree/main/plugins) y el catálogo en `.claude-plugin/marketplace.json`. Las reglas están en `plugins/AGENTS.md`: una carpeta por skill, un nombre igual a su carpeta, una descripción que diga qué hace y cuándo usarlo, y la versión subida en todos los lugares donde aparece. Antes de abrir un PR:

```bash
python3 plugins/scripts/validate.py
python3 -m unittest discover -s plugins/tests
claude plugin validate . --strict
```
