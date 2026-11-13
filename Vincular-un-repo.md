English: [[Linking a Repo|Linking-a-Repo]]

# Vincular un repo

Vincular un repo es crear una **app** en keel y agregarle sus **scopes**: los destinos de deploy (`prod`, `stg`…), cada uno apuntando a un servicio de Dokploy (un Application o un Compose). Además, el repo necesita en GitHub un secret con el token de CI de la app, la variable `KEEL_API_URL` y un workflow que avise a keel del resultado del CI.

## Con `keel init` (recomendado)

Desde la carpeta del repo, con [`gh`](https://cli.github.com) instalado y con sesión, y con `keel login` hecho:

```bash
keel init --scope prod=<id-o-url-de-dokploy> --scope stg=<id-o-url-de-dokploy> --pr
```

`keel init` hace todo de punta a punta y **se puede repetir**: lo que ya está se salta.

1. **Crea la app** en keel (necesita rol `admin`; sin terminal, pasa `-y`).
2. **Agrega los scopes.** `--scope alias=<id|url>` se repite; un alias que ya existe se salta. En una terminal, sin `--scope`, te deja elegir entre los servicios de Dokploy. Para un Compose, `--tag-variable alias=VARIABLE` indica la variable del tag (por defecto `DOCKER_TAG`).
3. **Guarda el token de CI** de la app como secret del repo, por el stdin de `gh`: **nunca se imprime** (ni en la terminal, ni en el JSON, ni en una conversación). El secret se llama `DEPLOY_API_TOKEN`; `--secret <NOMBRE>` usa otro (letras, números y `_`, sin empezar por `GITHUB_`).
4. **Define la variable `KEEL_API_URL`** con la URL de la API que alcanzan los runners de GitHub (ver abajo).
5. **Escribe `.github/workflows/keel-release.yml`** y, con `--pr`, abre un PR desde la rama `keel/init`. Si el repo ya tiene un workflow de release que avisa a keel, no lo crea (ver abajo).
6. **Revisa todo** y avisa (▲) si GitHub no puede llegar a tu keel, por ejemplo un dominio `.internal` detrás de una VPN.

### Opciones

| Opción | Qué hace |
| --- | --- |
| `-y`, `--yes` | No pregunta antes de crear la app o rotar su token (obligatorio sin terminal) |
| `--scope ALIAS=ID\|URL` | Agrega un scope; se repite |
| `--tag-variable ALIAS=VARIABLE` | Variable del tag de un scope Compose (`DOCKER_TAG` por defecto) |
| `--secret <NOMBRE>` | Secret de GitHub para el token de CI (por defecto `DEPLOY_API_TOKEN`) |
| `--ci-api-url <url>` | Valor de `KEEL_API_URL`; reemplaza el que tenga el repo |
| `--workflow` | Crea `keel-release.yml` aunque el repo ya tenga un workflow que avisa a keel |
| `--force` | Reemplaza `keel-release.yml` aunque esté adaptado |
| `--pr` | Abre un PR con el workflow desde la rama `keel/init` |
| `--rotate-token` | Rota el token de CI de una app existente y reemplaza el secret en el mismo paso |
| `--check` | Solo revisa; no crea ni cambia nada. Sale con 2 si falta algo |
| `--no-github` | Se salta GitHub (secret, variable y PR) |
| `--show-token` | Con `--no-github`, muestra el token de CI **una sola vez** en la terminal |

```bash
keel init -y --scope prod=<id-de-compose> --scope stg=<url-de-dokploy>
keel init -y --ci-api-url https://gateway.example.com/keel/api --secret DEPLOY_API_TOKEN
keel init --rotate-token
keel init --pr
keel init --check --json
```

> **Seguridad.** El token de CI solo pasa por el stdin de `gh`, nunca por argumentos ni por la salida. Sin `gh` (o sin sesión), `keel init` **se detiene antes de crear nada**: el token solo se muestra una vez y no tendría dónde guardarse. `--no-github --show-token` es la única forma de verlo, y es para una persona en su propia terminal, nunca para un agente ni un log de CI. `--rotate-token` invalida el token que usa el CI en ese momento.

### `KEEL_API_URL`: la URL que alcanzan los runners

La variable `KEEL_API_URL` del repo es la URL de la API de keel **desde los runners de GitHub**, que puede no ser la misma que usas tú. `keel init` elige su valor así:

1. `--ci-api-url <url>` si lo pasas: **reemplaza** el valor que tenga el repo.
2. Si no, **respeta el valor que el repo ya tenga**; un keel interno no lo "corrige".
3. Si el repo no tiene ninguno, usa la URL guardada con `keel login --ci-api-url` para toda la organización.
4. Si tampoco hay, usa la URL de la API de `keel login`.

Caso típico: keel corre en una red interna y un gateway público reenvía `/ci-result`.

```bash
# una vez, para toda la org
keel login --org github.com:acme --api-url https://keel.acme.internal/api \
  --ci-api-url https://gateway.example.com/keel/api

# en cada repo: toma la URL del gateway si el repo aún no tiene KEEL_API_URL
keel init -y --scope prod=<id-de-dokploy>
```

### Un workflow de release propio

Si el repo ya tiene un workflow de release que avisa a keel (llama a `/ci-result` o tiene un job `notify-keel`, p. ej. en `.github/workflows/main.yml`), `keel init` **no crea** `keel-release.yml`: el tuyo ya hace el trabajo. `--workflow` lo crea igual, pero entonces habría dos workflows avisando del mismo tag; úsalo solo si de verdad lo quieres.

### Servidores antiguos

Crear la app, sus scopes y rotar su token desde la CLI necesita un servidor keel **v0.8.0 o posterior**. Con uno anterior, `keel init` solo revisa y la app se crea en el admin. Ver [[Desplegar el servidor|Desplegar-el-servidor]] para actualizar.

## Desde el admin

1. Entra al admin (`https://keel.example.com/`) como admin.
2. **Apps → Nueva app**: pega la URL del repo de GitHub. Copia el token de CI que aparece: **solo se muestra una vez**.
3. En la app, **agrega sus scopes**: el nombre (lo que eliges en `keel deploy -s`, p. ej. `prod`) y la URL del servicio copiada del dashboard de Dokploy (`…/services/application/<id>` o `…/services/compose/<id>`). Para un Compose puedes indicar la variable del tag; vacía es `DOCKER_TAG`.
4. En el repo de GitHub (Settings → Secrets and variables → Actions):
   - Variable `KEEL_API_URL` = `https://keel.example.com/api` (o la URL pública que alcancen los runners).
   - Secret `DEPLOY_API_TOKEN` = el token de CI de la app. Pégalo directamente en GitHub, no en un chat ni en un archivo del repo.
   - Copia [`templates/github/keel-release.yml`](https://github.com/reitmas32/keel/blob/main/templates/github/keel-release.yml) a `.github/workflows/` y reemplaza el paso `Test` por tus tests.

En **Configuración** de la app, un maintainer puede generar un nuevo token de CI (ver [[Admin y roles|Admin-y-roles]]).

## Preparar el servicio de Dokploy de cada scope

| Tipo | Requisito | Qué hace keel al desplegar `v1.4.0` |
| --- | --- | --- |
| Application | Proveedor **Docker** con imagen `<registry>/<owner>/<repo>:<algún tag>` | Cambia la imagen a `…:v1.4.0` y despliega (conserva usuario y token del registry) |
| Compose | La imagen usa la variable del tag (`image: ${DOCKER_IMAGE}:${DOCKER_TAG}`) y esa variable está en el Environment | Pone `DOCKER_TAG=v1.4.0` en el Environment, sin tocar el resto, y redespliega |

En un Compose, todos los servicios que usan esa variable se actualizan juntos. Si la variable no está definida en el Environment, keel no despliega y marca el deploy como fallido con el motivo.

## El workflow `keel-release.yml`

La plantilla corre en cada tag `v*.*.*` (de cualquier rama) y tiene dos jobs:

- **`build`**: tests (reemplaza el paso `Test`), build y push de la imagen a `ghcr.io/<owner>/<repo>:<tag>`.
- **`notify-keel`**: corre **siempre** (`if: always()`), aunque `build` falle, para que keel marque el deploy como fallido en vez de esperar hasta `expired`. Hace `POST ${KEEL_API_URL}/ci-result` con `Authorization: Bearer ${DEPLOY_API_TOKEN}` y el repo, commit, tag, estado (`success`, `failure` o `cancelled`) y el link del run, con reintentos.

Permisos: `contents: read` y `packages: write`.

## Comprobar el resultado

```bash
keel init --check     # sale 0 si todo está, 2 si falta algo
keel scopes           # los scopes de la app y el servicio de Dokploy de cada uno
keel context          # org, app e instancia de Dokploy de esta carpeta
```

Si `keel init` avisa que GitHub no puede llegar a la API, los deploys esperarán un resultado del CI que nunca llega: ver [[Solución de problemas|Solucion-de-problemas]].
