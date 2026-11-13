English: [[Troubleshooting]]

# Solución de problemas

## Primeros pasos

```bash
keel context      # ¿a qué org, app e instancia de Dokploy apunta esta carpeta?
keel whoami       # ¿quién soy para keel, con qué rol?
keel doctor       # API de keel y Dokploy: sale 0, 10 (red) o 2 (configuración o key)
keel init --check # ¿el repo está bien vinculado?
```

## Errores y códigos de salida

Con `--json`, o siempre que la salida no es una terminal, un error imprime un objeto JSON y el proceso sale con el código de su tipo:

```json
{"ok": false, "error": {"kind": "service_ambiguous", "exit_code": 5,
  "message": "…", "details": {"candidates": ["shop/staging/api", "shop/production/api"]}}}
```

En scripts, decide por `kind`, no por el mensaje (que suele estar en español). `details` es estructurado y puede faltar.

| kind | exit | Qué hacer |
| --- | --- | --- |
| `error` | 1 | Lee el mensaje |
| `config` | 2 | Falta el login, la org o la key de Dokploy: `keel login`, `keel config check`, `keel config migrate` |
| `target_unmapped` / `target_ambiguous` / `target_unknown` | 3 | Ninguna instancia (o varias) para esta carpeta, o `--target` no existe: `keel targets`, y elige con `--target org/instancia` |
| `service_not_found` | 4 | `keel get services <parte del nombre>`; para scopes, `keel scopes` |
| `service_ambiguous` | 5 | Usa el nombre completo `proyecto/entorno/nombre` de `details.candidates`; en logs de un Compose, `--container` |
| `network` | 10 | DNS, conexión o timeout. `keel doctor`; un panel privado que no resuelve suele ser la VPN apagada |
| `auth` | 11 | Dokploy o keel rechazó la credencial: renuévala en el archivo de instancia o con `keel login` |
| `api` | 12 | Dokploy respondió otro error. Un 404 en un procedimiento suele ser una versión de Dokploy que no lo tiene: `keel api` |
| `refused` | 20 | La política dijo que no (borrado, procedimiento fuera de la allowlist, `--unset` de una clave que no existe, valor vacío…) |
| `terminal_approval_required` | 21 | La instancia exige aprobar en una terminal: ejecuta tú el `keel apply --plan … --approve …` |
| `approval_mismatch` | 22 | El token no es de ese plan: `keel plan show <plan_id>` |
| `plan_unavailable` | 23 | Vencido, ya aplicado o desconocido: planea de nuevo y vuelve a aprobar |
| `drift` | 24 | El remoto cambió después del plan: lee, planea y aprueba de nuevo |
| `keel_managed` | 25 | El servicio es un scope de keel: `keel deploy -s <scope> -v …` o `keel rollback` |
| `keel_unreachable` | 26 | En el repo de una app no se pudo preguntar a keel si el servicio es un scope: `keel doctor` |
| `git_state` | 27 | `create-version` no etiqueta: origin de otra org, rama no sincronizada, tag existente o versión no semver |
| `ci_failed` | 28 | El deploy seguido con `--wait` terminó en `ci_failed`, `deploy_failed` o `expired` |
| `unauthorized` | 29 | keel rechazó el token personal o exige uno: crea uno en **Tokens de API** y ejecuta `keel login` |
| `cancelled` | 30 | Alguien dijo que no, o se interrumpió la espera; el deploy puede seguir: `keel deploys <id>` |
| `locked` | 31 | El scope está bloqueado: el mensaje dice quién, cuándo y por qué |
| `missing_input` | 32 | Falta una opción y no hay terminal para preguntarla (`-s`, `-v`/`-r`/`-l`, `-y`, `-m`, `--org`…) |
| `forbidden` | 33 | Tu rol no permite esa acción en esa app o scope: `keel whoami`; un admin da acceso |

`keel init --check` sale con 2 si falta algo.

## Casos comunes

### Un deploy se queda en `waiting_ci` y termina en `expired`

El CI nunca avisó a keel. Revisa en orden:

1. ¿Corrió el workflow para ese tag? `keel versions` muestra el estado de su CI.
2. ¿El workflow tiene un job que llama a `/ci-result` con `if: always()`? (`notify-keel` en la plantilla).
3. ¿Los runners de GitHub **alcanzan** la URL de `KEEL_API_URL`? Con runners hospedados por GitHub, un dominio interno (`.internal`, detrás de VPN) no funciona. `keel init` lo avisa con ▲. Opciones:
   - un gateway público delante de `/ci-result`: `keel init --ci-api-url https://gateway.example.com/keel/api` (o `keel login --ci-api-url` para toda la org);
   - runners self-hosted dentro de la red.
4. ¿El secret (`DEPLOY_API_TOKEN` o el de `--secret`) tiene el token de CI vigente? Si se rotó en el admin, actualízalo, o usa `keel init --rotate-token`.

Si el repo ya tiene `KEEL_API_URL`, `keel init` lo respeta: para cambiarlo pasa `--ci-api-url`.

### `keel init` solo revisa y no crea la app

Tu servidor keel es anterior a v0.8.0: crear apps, scopes y tokens desde la CLI necesita v0.8.0 o posterior. Actualiza la imagen subiendo la tag fija en el compose de Dokploy (ver [[Desplegar el servidor|Desplegar-el-servidor]]) o crea la app en el admin.

### `keel init` se detiene antes de crear nada

Falta `gh` o no tiene sesión. Es a propósito: el token de CI se muestra una sola vez y no tendría dónde guardarse. Instala `gh` y ejecuta `gh auth login`.

### `keel init` no escribe `keel-release.yml`

El repo ya tiene un workflow de release que avisa a keel (llama a `/ci-result` o tiene un job `notify-keel`). Es lo correcto; `--workflow` lo crea igual si de verdad quieres dos.

### `keel_managed` al planear un deploy o un cambio de env

El servicio de Dokploy es un scope de keel. Despliega con `keel deploy -s <scope> -v <versión>` (también para redesplegar la versión actual) o `keel rollback -s <scope>`. Si el plan era de env y tocaba la variable del tag (`DOCKER_TAG`), quita esa clave: la versión solo cambia con `keel deploy`. `--not-keel-managed` **no** levanta esta regla.

### `drift` al aplicar

El env o el Compose remoto cambió después de crear el plan. Vuelve a leer (`keel get env`, `keel get compose`), rehaz el cambio sobre el estado nuevo, planea y pide aprobación otra vez. Nunca apliques un plan nuevo sin mostrarlo.

### `terminal_approval_required`

La instancia tiene `DOKPLOY_APPROVAL=terminal`: una persona debe aplicar desde una terminal real, reescribiendo el id corto del plan. Si un agente preparó el plan, la persona ejecuta:

```bash
keel apply --plan <plan_id> --approve <approval_token_sha256>
```

### `keel_unreachable`

En el repo de una app, keel no pudo responder si el servicio es un scope (servidor caído, inalcanzable, o anterior a v0.5.0). Ejecuta `keel doctor`. Solo si una persona confirma que el servicio no es un scope, repite el plan con `--not-keel-managed`.

### `deploy_failed`

El CI pasó pero Dokploy falló:

```bash
keel deploys <id> --log            # línea de tiempo + log de deploy de Dokploy, redactado
keel logs -s <scope> --since 15m
```

En un scope Application, revisa que el proveedor sea Docker; en un Compose, que la imagen use la variable del tag y que esa variable exista en su Environment.

### Un log muestra algo que parece una credencial

La redacción es de mejor esfuerzo. No copies la línea: indica el servicio y la línea a quien corresponda.

## Seguridad, otra vez

> - Los tokens nunca van en la línea de comandos: `keel login` los pide sin eco.
> - Los valores nunca se imprimen: usa `get env` (claves y largos), `env diff` (hashes) y `env-copy`.
> - Los planes los aprueba una persona; no reintentes un rechazo buscando otro camino.
