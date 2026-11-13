English: [[Operating Dokploy|Operating-Dokploy]]

# Operar Dokploy

La misma CLI opera Dokploy con tu API key, para todo lo que no es desplegar una versión: leer logs, env, Compose, dominios y bases, y cambiar infraestructura. Viene de [dokploy-agent](https://github.com/reitmas32/agentic-dokploy).

> **Reglas**
> - **Las lecturas nunca muestran secretos.** Env: claves y largos; logs y respuestas: redactados.
> - **Todo cambio es un plan** que caduca, lo aprueba una persona y se aplica **una sola vez** con su token. Un plan, una aprobación, un `apply`.
> - **Los valores nunca van en la línea de comandos.** No existe `--set KEY=valor`, a propósito.
> - **No hay borrados.** Servicios, bases, volúmenes, mounts o dominios se eliminan en el panel de Dokploy.
> - **Un scope de keel se despliega con keel** (`keel_managed`, ver abajo).

Requiere la configuración de Dokploy en `~/.keel/dokploy/` (ver [[Instalación|Instalacion]]). Los comandos imprimen JSON.

## Qué instancia y qué servicio

Sin `--target`, la instancia sale de `KEEL_TARGET`, después de la carpeta actual (la instancia cuyo `DOKPLOY_PATHS` la contiene), después de la marcada `default = true` y por último de la única que haya. `keel context` dice cuál eligió y por qué. Un `org` solo sirve cuando esa organización tiene una sola instancia llamada `production`.

Un servicio se nombra `nombre`, `entorno/nombre` o `proyecto/entorno/nombre` (p. ej. `shop/production/api`). Si el nombre es ambiguo, keel responde `service_ambiguous` con los candidatos.

## Leer (sin plan ni aprobación)

```bash
keel get projects                                 # proyectos y cuántos servicios tienen
keel get services [filtro]                        # apps, Composes y bases con entorno y estado
keel get service shop/production/api              # servidor, origen, imagen, claves de env, dominios; scope y versión de keel
keel get service shop/production/api --raw        # respuesta completa de la API, redactada
keel get env shop/production/api                  # claves y largo de cada valor, nunca valores
keel get compose --service shop/production/api --show-compose   # definición sin bloques de environment ni secretos
keel get mounts shop/production/api
keel get domains shop/production/api              # solo los del registro de Dokploy (no las rutas por labels de Traefik)
keel get deployments shop/production/api --limit 15
keel get logs shop/production/api -f              # logs en vivo, redactados
keel get logs shop/production/api --container web --since 10m --search error
keel get deploy-log shop/production/api [--deployment <id>]   # log de build/deploy, redactado
keel get servers · keel get server --id <id> · keel get server-services --id <id>
keel get containers [--server-id <id>]
keel get destinations                             # destinos de backup (S3 y compatibles), sin credenciales
keel get backups shop/production/db
keel get raw <procedimiento> --param k=v          # cualquier lectura, redactada (*.readLogs se rechaza: usa get logs)
keel api [filtro]                                 # lecturas que responde este panel y mutaciones que la CLI puede planear
```

Para una base de datos, `get service` muestra host, puerto, base, usuario, imagen y límites (contraseña redactada). `get deploy-log` sobre una base cae a los logs del servicio. `--container` es obligatorio en un Compose con varios contenedores.

`keel get env <svc> --write-to /ruta/absoluta/nueva` guarda el bloque real en un archivo nuevo, solo legible por su dueño. Úsalo con cuidado y nunca para pasar un valor a otro servicio: para eso está `env-copy`.

## Comparar variables: `keel env diff`

```bash
keel env diff shop/staging/api shop/production/api
keel env diff shop/staging/api shop/production/api --key STRIPE_KEY --key JWT_KEY
keel env diff shop/production/api shop/production/api --target-b acme/dr   # B en otro Dokploy
```

Compara los env de dos servicios **sin mostrar valores**: cada valor se convierte en un hash en memoria y solo se comparan hashes. Responde:

| Campo | Qué es |
| --- | --- |
| `equal` | `true` si los dos env son iguales (o, con `--key`, si esas claves existen en ambos con el mismo valor) |
| `only_in_a` / `only_in_b` | Claves que solo tiene A o solo B |
| `different_value` | Claves en ambos con distinto valor |
| `same_value` | Claves en ambos con el mismo valor |
| `missing_in_both` | Con `--key`: claves que no tiene ninguno |

`--key` (se repite) limita la comparación a esas claves; `--target-b org/instancia` lee B de otra instancia de Dokploy. Es la forma de comprobar, después de un `env-copy`, que la copia quedó igual.

## Cambiar: plan → aprobación → apply

```bash
keel plan env-patch shop/production/api --set SENTRY_DSN --unset OLD_FLAG --redeploy
# imprime plan_id, operation, changes, target, keel, warnings, expires_at y approval_token_sha256
keel apply --plan <plan_id> --approve <approval_token_sha256>
```

1. **`plan`** valida, resuelve nombres a ids y guarda un plan que caduca. Imprime `plan_id`, `operation`, `changes`, `target` (la instancia), `keel` (la nota de la regla de keel), `warnings`, `expires_at` y `approval_token_sha256`.
2. **Una persona revisa** el resumen y el destino, y aprueba.
3. **`apply`** ejecuta ese plan una sola vez contra la instancia guardada en el plan.

Las instancias con `DOKPLOY_APPROVAL=terminal` exigen además que una persona reescriba el id corto del plan en una terminal real (`terminal_approval_required` si no hay terminal).

```bash
keel plan list                      # planes pendientes con su destino y vencimiento
keel plan show <plan_id>            # un plan de nuevo, con su token de aprobación
keel plan prune                     # borra los vencidos (local)
keel plan prune --all [-y]          # también los pendientes; backups y auditoría se conservan
```

Si el remoto cambió después de planear, `apply` se niega con `drift`: lee de nuevo, planea de nuevo y vuelve a pedir aprobación.

## Variables de entorno

### `env-patch`: cambiar algunas claves

```bash
keel plan env-patch shop/production/api --set STRIPE_KEY --redeploy        # pregunta el valor sin eco
keel plan env-patch shop/production/api --set-from-file TLS_KEY=/ruta/abs/tls.key
keel plan env-patch shop/production/api --unset OLD_FLAG
printf '%s' 'debug' | keel plan env-patch shop/production/api --set LOG_LEVEL   # un valor no secreto por stdin
```

Los valores de `--set` vienen, en orden, de `$KEEL_SET_<KEY>` del proceso `keel`, de un prompt oculto (solo en terminal) o de stdin (solo con un único `--set`). **Nunca de un argumento.** Los valores vacíos se rechazan; para quitar una clave usa `--unset` (falla si no existe). El resumen dice claves agregadas, cambiadas o quitadas, sus largos y de dónde salió cada valor (`value_sources`).

### `env-set`: reemplazar todo el env

```bash
keel plan env-set shop/production/api --file /ruta/abs/nuevo.env --redeploy
```

### `env-copy`: copiar un secreto de un servicio a otro

```bash
keel plan env-copy --from shop/staging/api --to shop/production/api --key STRIPE_KEY
keel plan env-copy --from shop/staging/auth --to shop/production/api --key RSA_PRIVATE:JWT_KEY --overwrite --redeploy
keel plan env-copy --from shop/production/api --from-target acme/legacy --to shop/production/api --key STRIPE_KEY
```

Copia variables delicadas (API keys, secretos, llaves RSA) **sin que el valor pase por la terminal, los argumentos, stdout ni un agente**: keel lo lee de Dokploy, lo guarda tal cual en el plan y lo escribe en el destino al aplicar.

| Opción | Qué hace |
| --- | --- |
| `--key KEY` | Copia esa clave con el mismo nombre; se repite |
| `--key ORIGEN:DESTINO` | La copia con otro nombre |
| `--overwrite` | Necesario si el destino ya tiene la clave **con otro valor**; si tiene el mismo valor, se deja igual |
| `--from-target org/instancia` | Lee el origen de otra instancia de Dokploy |
| `--redeploy` | Redespliega el destino en el mismo plan |
| `--not-keel-managed` | Ver la regla de keel |

El resumen incluye `copied_from`, las claves agregadas o cambiadas y sus largos. Después de aplicar, compruébalo:

```bash
keel env diff shop/staging/api shop/production/api --key STRIPE_KEY    # equal: true
```

No uses `get env --write-to` más `env-patch` para copiar un valor: pasaría por un archivo que alguien maneja.

### `env-restore`: deshacer un cambio de env

Cada plan de env guarda antes un backup local del env actual (sin valores en el listado).

```bash
keel get env-backups shop/production/api
keel plan env-restore shop/production/api --backup <fecha o prefijo> --redeploy
```

Los cambios de env, Compose y mounts se aplican en el siguiente deploy; con `--redeploy` ese deploy es parte del plan.

## Compose

```bash
keel get compose --service shop/production/web --write-to /ruta/abs/compose.yaml   # el archivo no debe existir
# edita el archivo (puede tener secretos: no lo imprimas)
keel compose diff shop/production/web --file /ruta/abs/compose.yaml    # diff saneado
keel plan compose-update --service shop/production/web --file /ruta/abs/compose.yaml --redeploy
keel plan compose-create --environment shop/production --name docs --file compose.yaml [--server <id o nombre>]
keel plan compose-settings shop/production/docs --source-type raw --name docs --description "…"
```

`compose diff` y el resumen de `compose-update` ocultan environment y secretos como `[REDACTED]`. Si la imagen de un scope de keel deja de usar la variable del tag, el plan lo avisa: keel ya no podría desplegarlo.

Copia local de un Compose: `keel backup compose --compose-id <id> --version <etiqueta> [--commit]` lo guarda en un checkout existente (revisa su origin y rama); nunca hace push. No es para Composes con secretos escritos en el archivo.

## Mounts

```bash
keel plan mount-create shop/production/api --type volume --mount-path /data --volume-name api-data
keel plan mount-create shop/production/api --type bind --mount-path /certs --host-path /etc/certs
keel plan mount-create shop/production/api --type file --mount-path /app/config.json --file ./config.json --redeploy
```

## Bases de datos y backups

```bash
keel plan postgres-create --environment-id <id> --name db --database-name shop --database-user shop --password-env SHOP_DB_PASSWORD
keel plan mongo-create --environment shop/production --name mongo --database-user shop --password-env MONGO_PASSWORD --docker-image mongo:8
keel plan deploy shop/production/db         # después de crearla
keel get destinations
keel plan backup-create shop/production/db --database shop --destination <id o nombre> \
  --schedule "30 3 * * *" --prefix shop/ --keep-latest-count 7
```

La contraseña se lee de la variable de entorno indicada (`--password-env`) **solo al aplicar**; nunca va en el plan ni en la línea de comandos.

## Acciones sobre servicios

```bash
keel plan deploy|redeploy|start|stop shop/production/worker
keel plan raw-post <procedimiento> --body-file body.json   # solo procedimientos en security.raw_post_allowlist; borrados siempre rechazados
```

## La regla de keel (`keel_managed`)

Un servicio de Dokploy que es un **scope de keel** se despliega solo con keel. Así ningún deploy se salta el CI ni deja desactualizados `keel scopes` o `keel rollback`.

- `keel plan deploy|redeploy` sobre un scope de keel → `keel_managed` (25). Usa `keel deploy -s <scope> -v <versión>` o `keel rollback -s <scope>`.
- Un plan de env no puede cambiar ni quitar la variable del tag de un scope Compose (`DOCKER_TAG` salvo que el scope indique otra) → `keel_managed`.
- `compose-update` sobre un scope avisa si la imagen deja de usar la variable del tag. Trátalo como bloqueante.
- En el repo de una app de keel, si no se puede preguntar al servidor → `keel_unreachable` (26).
- Fuera del repo de una app, el plan solo anota "no verificado con keel".

`--not-keel-managed` deja pasar un plan cuando keel no se puede consultar y una persona confirma que el servicio no es un scope; queda anotado en el resumen. **No levanta `keel_managed`.**

## Archivos locales

Planes, backups de env y `audit.jsonl` viven en el directorio de estado (`--state-dir`), solo legible por su dueño. No leas ni compartas los archivos de instancias ni de planes: tienen credenciales y valores de env.
