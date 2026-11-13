English: [[Installation]]

# Instalación

La CLI `keel` es un solo binario (Rust) para Linux, macOS y Windows, en x86_64 y arm64. Solo necesita `git`; para `keel init` también hace falta [`gh`](https://cli.github.com) con sesión iniciada.

## Instalar la CLI

```bash
# Linux y macOS (instala en ~/.local/bin; KEEL_INSTALL_DIR para otro lugar)
curl -fsSL https://github.com/reitmas32/keel/releases/latest/download/install.sh | sh
```

```powershell
# Windows (instala en %LOCALAPPDATA%\keel\bin y lo agrega al PATH del usuario)
irm https://github.com/reitmas32/keel/releases/latest/download/install.ps1 | iex
```

Con un gestor de paquetes:

```bash
# Homebrew (macOS y Linux), cuando exista el tap reitmas32/homebrew-tap
brew install reitmas32/tap/keel
```

```powershell
# Scoop (Windows)
scoop install https://github.com/reitmas32/keel/releases/latest/download/keel.json
```

Los dos scripts comprueban el binario contra `SHA256SUMS` de la release. Cada release adjunta además la fórmula (`keel.rb`) y el manifiesto de Scoop (`keel.json`).

### Instalación manual

Baja el binario de tu plataforma de la [última release](https://github.com/reitmas32/keel/releases/latest) y verifícalo:

| Plataforma | Archivo |
| --- | --- |
| Linux x86_64 / arm64 | `keel-x86_64-unknown-linux-musl` / `keel-aarch64-unknown-linux-musl` |
| macOS Intel / Apple silicon | `keel-x86_64-apple-darwin` / `keel-aarch64-apple-darwin` |
| Windows x86_64 / arm64 | `keel-x86_64-pc-windows-msvc.exe` / `keel-aarch64-pc-windows-msvc.exe` |

```bash
base=https://github.com/reitmas32/keel/releases/latest/download
asset=keel-aarch64-apple-darwin
curl -fsSLO "$base/$asset" && curl -fsSLO "$base/SHA256SUMS"
grep " $asset\$" SHA256SUMS | shasum -a 256 -c -     # sha256sum -c en Linux
install -m 755 "$asset" ~/.local/bin/keel
```

También puedes compilarla desde un clon del repo con `cargo install --path apps/cli`.

> La CLI de TypeScript (`keel-cli.tgz` por npm) quedó retirada. La configuración de `~/.keel` (orgs y organización activa) sigue sirviendo igual.

## Conectar una organización

Cada organización de GitHub tiene su propio servidor keel. `keel login` guarda la organización, la URL de su API y tu token personal, y la deja activa:

```bash
keel login --org github.com:<org> --api-url https://keel.example.com/api
```

- En una terminal, `keel login` sin opciones pregunta la organización y la URL.
- El token personal (`keel_pat_…`) se crea en el admin, en **Tokens de API** (ver [[Admin y roles|Admin-y-roles]]). `keel login` lo **pide sin eco** y lo comprueba contra el servidor antes de guardarlo (`unauthorized` si lo rechaza).
- **No pongas el token en la línea de comandos.** Existe `--token`, pero queda en el historial del shell; deja que `keel login` lo pregunte, o expórtalo en `KEEL_TOKEN` para un comando concreto. `--token ""` borra el token guardado.
- `--ci-api-url <url>` guarda, para toda la organización, la URL de la API que alcanzan los runners de GitHub, si no es la misma que `--api-url` (p. ej. un gateway público delante de un keel interno). `keel init` la usa para la variable `KEEL_API_URL` de cada repo. Vacía (`--ci-api-url ""`) la borra. Ver [[Vincular un repo|Vincular-un-repo]].

```bash
keel login --org github.com:acme --api-url https://keel.acme.internal/api \
  --ci-api-url https://gateway.example.com/keel/api
```

Con `KEEL_API_AUTH=required` en el servidor, todo comando de keel necesita token y cada deploy guarda quién lo pidió.

### Varias organizaciones

```bash
keel use                         # elige la organización activa (pregunta en una terminal)
keel use github.com:acme         # cámbiala directamente
keel --org github.com:otra versions   # solo para este comando (o KEEL_ORG)
```

La configuración vive en `~/.keel`:

```text
~/.keel/
├── current                         organización activa
├── github.com:acme/config.json     { "org", "apiUrl", "token"? }  chmod 600
└── dokploy/                        opcional, chmod 700 (ver más abajo)
```

En Windows las carpetas se llaman `github.com_<org>` (`:` no es válido en un nombre de archivo).

## Comprobar dónde estás

```bash
keel context      # (alias: keel remote) org y app de esta carpeta; instancia de Dokploy y por qué se eligió
keel whoami       # nombre, email, rol, permisos por app y scope, rol máximo del token
keel doctor       # API de keel y Dokploy (DNS, panel, key, versión); sale 0, 10 (red) o 2 (config)
```

## Acceso a Dokploy (opcional)

Los comandos de versiones y deploys solo necesitan el servidor keel. Para operar Dokploy directamente (`get`, `plan`, `apply`, `backup`, `keel logs`, `keel deploys --log`) hace falta tu API key de Dokploy, en un archivo por instancia:

```text
~/.keel/dokploy/
├── config.toml                 [security]: allow_http, log_tail_max, raw_post_allowlist, plan_ttl_seconds
└── instances/<org>.env         chmod 600: DOKPLOY_URL, DOKPLOY_API_KEY, DOKPLOY_PATHS, DOKPLOY_APPROVAL…
```

`DOKPLOY_PATHS` asocia carpetas a la instancia, así un repo elige su Dokploy solo. Estos archivos los edita la persona; nunca los pegues en un chat ni se los muestres a un agente.

```bash
keel config check            # valida la configuración sin leer credenciales
keel targets                 # instancias, sus carpetas, modo de aprobación y la de por defecto
keel config migrate --dry-run   # si venías de dokploy-agent: ~/.config/dokploy-agent → ~/.keel/dokploy
keel config migrate
```

Ver [[Operar Dokploy|Operar-Dokploy]] para cómo se elige la instancia.

## Actualizar

```bash
keel update           # reemplaza el binario por el de la última release, verificado con SHA256SUMS
keel update --check   # solo avisa si hay una versión nueva
keel --version
```

`keel update` lee GitHub con `KEEL_GITHUB_TOKEN`, `GITHUB_TOKEN`, `GH_TOKEN` o `gh auth token`, en ese orden.

## Autocompletado

```bash
keel completions zsh > ~/.zfunc/_keel     # bash, zsh, fish, powershell, elvish
```

## Opciones globales

| Opción | Para qué |
| --- | --- |
| `--json` | Salida JSON, errores incluidos. Sin terminal los errores ya salen en JSON |
| `--org <github.com:org>` · `KEEL_ORG` | Organización distinta de la activa |
| `--target <org/instancia>` · `KEEL_TARGET` | Instancia de Dokploy |
| `--config <ruta>` · `KEEL_CONFIG` | Otro `config.toml` de Dokploy |
| `--state-dir <ruta absoluta>` | Dónde viven planes, backups de env y `audit.jsonl` |
| `KEEL_TOKEN` | Token personal para este comando |

Sin terminal (un script, un agente), keel no pregunta: hay que pasar lo que normalmente pregunta (`-s`, `-v`/`-r`/`-l`, `-y`, `-m`, `--org`, `--api-url`) o falla con `missing_input` (32).
