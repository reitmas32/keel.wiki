English: [[Versions and Deploys|Versions-and-Deploys]]

# Versiones y deploys

Estos comandos pasan por el servidor keel. Se ejecutan desde la carpeta del repo: la carpeta decide la app. Todo comando que elige un scope usa `-s/--scope` (`--service` sigue funcionando como alias oculto para scripts anteriores a keel-cli 0.3.0).

## Crear una versión

```bash
keel create-version v1.4.0              # valida y publica el tag (desde cualquier rama)
keel create-version v1.4.0 -d stg       # además pide el deploy de esa misma versión a stg
keel create-version v1.4.0 -d stg --wait   # y lo sigue hasta el final
```

`create-version` funciona **desde cualquier rama**: el CI corre sobre el tag. Se detiene sin crear nada (`git_state`, exit 27) si:

- el `origin` del repo no pertenece a la organización activa,
- la rama local y su remota no apuntan al mismo commit (adelantada, atrasada, divergente, o nunca subida),
- el tag ya existe en el remoto o en local,
- la versión no es semver con prefijo `v` (`v1.4.0`, `v2.0.0-rc.1`),
- con `-d <scope>`, el scope no existe en la app (se revisa antes de crear el tag).

Al publicar el tag lo registra en keel como pendiente, con su rama y quién lo creó (`user.name` y `user.email` de git). Para crear y desplegar sin carreras con otras personas, usa `create-version -d`: despliega exactamente la versión que acabas de crear.

## Ver versiones

```bash
keel versions          # 20 por defecto
keel versions -n 50    # hasta 200
```

```text
  VERSIÓN   RAMA           CREADA POR   CREADA      CI           DURACIÓN DEL CI
  v1.1.0    main           Bruno        hoy 16:35   ✖ CI falló   12s
            └ https://github.com/acme/shop/actions/runs/102
  v1.0.0    hotfix/login   Ana          hoy 16:35   ✔ CI ok      26s
  2 versiones · última lista para desplegar: v1.0.0
```

Estados del CI: `◌ CI en curso`, `✔ CI ok`, `✖ CI falló`, `✖ CI cancelado`, o `◷ sin resultado del CI` si no avisó dentro de `KEEL_CI_EXPIRY_MINUTES`. Las que no pasaron muestran el link a su run.

## Desplegar

```bash
keel deploy -s prod -v v1.4.0            # una versión exacta
keel deploy -s prod -r                   # la más alta cuyo CI pasó (--latest-ready)
keel deploy -s stg -l                    # la más alta del remoto, esté como esté su CI (--latest)
keel deploy -s prod -v v1.4.0 --wait     # espera el final; sale con 28 si falla
keel deploy -s prod -v v1.4.0 --rollback-on-failure   # si Dokploy falla, vuelve a la versión anterior
```

| Opción | Versión | Para qué |
| --- | --- | --- |
| `-v v1.4.0` | esa | lo más seguro: no depende de qué más se haya publicado |
| `-r` (`--latest-ready`) | la más alta cuyo CI pasó | producción y rollbacks |
| `-l` (`--latest`) | el tag semver más alto, esté como esté su CI | probar lo último en staging |

Antes de pedir el deploy, keel dice qué versión eligió, quién la creó y cómo va su CI. Con `-l`, si la versión la creó otra persona, pregunta; sin terminal solo lo avisa. Prefiere `-v` en producción.

El servidor espera al CI: el deploy pasa por `waiting_ci → ci_passed → deploying → deployed`, o termina en `ci_failed`, `deploy_failed` o `expired`. `--rollback-on-failure` implica `--wait`; si el deploy termina en `deploy_failed`, vuelve a desplegar la versión anterior. Igual sale con 28, y el error trae los dos deploys (`details.deploy` y `details.rollback`).

Qué hace keel en Dokploy al llegar a `deployed`: en un Application cambia la imagen a `…:<tag>`; en un Compose pone la variable del tag (`DOCKER_TAG` salvo que el scope indique otra) en su Environment y redespliega. Ver [[Vincular un repo|Vincular-un-repo]].

> Para redesplegar un scope a la versión que ya corre, usa `keel deploy -s <scope> -v <versión-actual>`, nunca un redeploy desde Dokploy.

## Promover

```bash
keel changes -s prod -v v1.4.0           # qué commits y PRs recibiría prod
keel promote --from stg --to prod
keel promote --from stg --to prod -y --rollback-on-failure   # sin terminal, -y es obligatorio
```

`promote` despliega en `--to` exactamente el tag y el commit que corre `--from`. Se niega si `--from` no tiene nada desplegado, si `--to` está bloqueado o si ya corre esa versión (salvo `--force`). Acepta `--wait` y `--rollback-on-failure`.

## Ver qué cambia

```bash
keel changes -s prod                  # entre lo desplegado y la versión semver más nueva
keel changes -s prod -v v1.4.0        # o una versión concreta
```

Lista los commits con su número de PR; `removed` son los commits que un rollback quitaría. Hace `fetch` de los tags primero.

## Rollback

```bash
keel rollback -s prod                 # a la versión anterior que llegó a deployed en ese scope
keel rollback -s prod --to v1.2.0     # a una versión anterior concreta que ya se desplegó ahí
keel rollback -s prod -y --wait       # sin terminal, -y es obligatorio
```

Vuelve a desplegar la versión anterior que llegó a `deployed` en ese scope, saltándose las que fallaron, con el mismo commit. Pide confirmación y no arranca si hay un deploy en curso en ese scope. Un segundo `rollback` deshace el primero.

## Bloquear y desbloquear

```bash
keel lock -s prod -m "incidente 4521"
keel unlock -s prod
```

Mientras un scope está bloqueado, keel rechaza sus deploys, promotes y rollbacks con `locked` (exit 31). `keel scopes` y `keel status` muestran 🔒, quién lo bloqueó, cuándo y por qué. Bloquear y desbloquear requiere rol `maintainer`. Un bloqueo se respeta: solo quien corresponde decide `keel unlock`.

## Estado, scopes y deploys

```bash
keel status                    # cada scope con su versión actual y último deploy, la versión más nueva y su CI, y el estado en Dokploy
keel scopes                    # scopes de la app: servicio de Dokploy, tipo, versión actual, último deploy, 🔒
keel deploys                   # deploys de la app, del más reciente al más antiguo
keel deploys -s staging -n 50  # solo un scope, hasta 50
keel deploys d3f1              # detalle y línea de tiempo (id o sus primeros caracteres)
keel deploys d3f1 --log        # además el log de build/deploy de Dokploy, redactado
```

```text
  SCOPE   DOKPLOY                     TIPO      VERSIÓN ACTUAL   ÚLTIMO DEPLOY
  prod    shop/production/api         Compose   v0.1.2           ✔ hoy 15:59 · 1m 02s
  stg     shop/staging/api            Compose   v0.1.3           ✖ v0.1.4 falló el CI · hoy 15:11
                                                                 └ El CI de v0.1.4 terminó con failure.
  2 scopes · despliega con `keel deploy -s <scope> -v <versión>`
```

```text
  VERSIÓN   SCOPE        ESTADO              PEDIDO      TERMINÓ     DURACIÓN   ID
  v1.5.0    staging      ◌ esperando CI      hoy 15:28   —           14s…       511db4d8
  v1.4.0    staging      ✔ desplegado        hoy 15:27   hoy 15:27   9s         2cf61934
  v1.3.1    production   ✖ falló el deploy   hoy 15:27   hoy 15:27   6s         06e41709
            └ Dokploy respondió 404 en /api/application.one: …
```

La versión actual de un scope es la de su último deploy exitoso. `--log` necesita la API key de Dokploy (ver [[Instalación|Instalacion]]).

`keel deploys` muestra los deploys que pasaron por keel; `keel get deployments <servicio>` muestra los deployments de Dokploy, incluidos los hechos fuera de keel.

## Logs de un scope

```bash
keel logs -s prod                         # últimas 200 líneas, redactadas
keel logs -s prod -f                      # en vivo hasta Ctrl-C
keel logs -s prod --since 15m --search error
keel logs -s prod --container web         # un contenedor de un Compose con varios
```

`--since` acepta `all`, `30s`, `10m`, `1h`, `2d`; `--tail` cambia el número de líneas. Necesita la API key de Dokploy.

## Roles necesarios

| Acción | Rol mínimo |
| --- | --- |
| Ver versiones, scopes, deploys, estado | `viewer` |
| `create-version` | `publisher` |
| `deploy`, `promote`, `rollback` | `deployer` |
| `lock`, `unlock` | `maintainer` |

Los roles pueden cambiar por app y scope. `keel whoami` muestra los tuyos. Ver [[Admin y roles|Admin-y-roles]].

## En scripts y agentes

Sin terminal keel no pregunta: pasa siempre `-s` y `-v` (o `-r`), `-y` para un rollback o promote aprobado, `-m` para `lock`, y `--json` para leer la salida. Los errores salen como JSON con `kind` y un código de salida estable (ver [[Solución de problemas|Solucion-de-problemas]]).
