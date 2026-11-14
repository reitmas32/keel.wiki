English: [[Admin and Roles|Admin-and-Roles]]

# Admin y roles

El admin es la interfaz web del servidor keel, en la raíz del dominio (`https://keel.example.com/`). Cada persona entra con su email y contraseña, y su rol decide qué puede hacer en el admin y con sus tokens de API.

## Primer acceso

1. Entra al admin **dejando el email vacío** y con `KEEL_ADMIN_PASSWORD`: eres el admin de arranque (`admin@localhost`), que también es dueño de los tokens creados antes de que existieran los roles. Esta entrada queda como **acceso de emergencia**.
2. En **Miembros**, invita a cada persona con su rol y mándale el enlace de invitación (un solo uso, vence en 7 días). Con él pone su contraseña.
3. Cada quien crea su token en **Tokens de API** y ejecuta `keel login` en su propia terminal (keel pide el token sin eco).
4. Cuando todos tengan token, define `KEEL_API_AUTH=required` en el servidor (ver abajo).

## Entrar con Foundathyon Accounts

Desde **v0.11.0**, si defines `ACCOUNTS_URL`, `ACCOUNTS_PUBLISHABLE_KEY` y `ACCOUNTS_APP_ID` (las mismas variables que usa Helm), el login del admin acepta tu cuenta de Foundathyon Accounts:

- **Contraseña**: tu email y la contraseña de Accounts.
- **Código por correo**: escribes tu email, Accounts te manda un código y entras con él.

Accounts solo confirma quién eres: para entrar tu email tiene que ser de un **miembro de keel** que no esté deshabilitado, y tu rol y permisos siguen siendo los de keel. Un miembro invitado queda activo con su primer login por Accounts (su enlace de invitación deja de funcionar). La contraseña propia de keel y `KEEL_ADMIN_PASSWORD` siguen funcionando como respaldo, también si Accounts no responde. Si tu cuenta de Accounts pide segundo factor (MFA), keel todavía no lo admite: entra con tu contraseña de keel.

Para copiar las variables de otro servicio sin ver sus valores:

```bash
keel plan env-copy --from Helm/production/helm-web --to Ops/production/keel \
  --key ACCOUNTS_URL --key ACCOUNTS_PUBLISHABLE_KEY --key ACCOUNTS_APP_ID
```

## Secciones

### Apps

Cada app vincula un repo de GitHub con sus scopes. **Nueva app** pide la URL del repo y muestra el token de CI **una sola vez** (también se puede crear con `keel init`, ver [[Vincular un repo|Vincular-un-repo]]). Dentro de una app:

| Página | Qué tiene |
| --- | --- |
| **Scopes** | Los destinos de deploy: alias, servicio de Dokploy (URL de `…/services/application/<id>` o `…/services/compose/<id>`), variable del tag de un Compose, versión actual, bloqueo. Agregar y desvincular scopes requiere `maintainer` |
| **Versiones** | Las versiones más recientes, de `keel create-version` o de su CI |
| **Deploys** | El historial de deploys, por scope |
| **Configuración** | Nombre, repo, URL de la API de keel; la tarjeta **GitHub Action** con la ruta `…/api/ci-result` y el header `Authorization: Bearer $DEPLOY_API_TOKEN`; generar un nuevo token de CI; la **zona peligrosa** para eliminar la app |

Desvincular un scope borra sus deploys y su bloqueo; eliminar una app borra sus scopes y su historial. **En ninguno de los dos casos se toca el servicio de Dokploy.**

### Rotar el token de CI

En **Configuración → GitHub Action**, un `maintainer` de la app puede generar un nuevo token de CI. El token anterior deja de funcionar en cuanto se genera el nuevo, así que actualiza el secret del repo enseguida. Desde la CLI, `keel init --rotate-token` hace las dos cosas en un paso y el token nunca se imprime:

```bash
keel init --rotate-token
```

### Miembros

Invitar personas, cambiar su rol base, darles permisos por repo y scope, generar un enlace de invitación nuevo (los anteriores dejan de funcionar) y deshabilitarlas (se cierra su sesión y sus tokens dejan de funcionar).

### Tokens de API

Tokens personales (`keel_pat_…`) para la CLI. Actúan con tu rol, o con su **rol máximo** si le pones uno menor. keel guarda solo su hash; el valor se muestra una vez al crearlo. Revocar un token corta el acceso de la CLI que lo use.

> Usa el token solo en `keel login` (que lo pide sin eco) o en `KEEL_TOKEN`. No lo pegues en la línea de comandos, en un chat ni en un archivo del repo.

### Auditoría

Cada cambio hecho desde la API o el admin: quién, qué, dónde y cuándo. Nunca guarda secretos.

### Confirmaciones

Las acciones destructivas o que invalidan algo (eliminar una app, desvincular un scope, generar un token de CI nuevo, revocar un token, deshabilitar un miembro, regenerar una invitación) se confirman en un **diálogo dentro de la página**, no con la ventana `confirm()` del navegador. Así funcionan también en navegadores embebidos o cuando el navegador bloquea los diálogos de la página.

## Roles

Los roles van de menos a más; cada uno puede todo lo del anterior:

| Rol | Puede |
| --- | --- |
| `viewer` | ver apps, sus scopes, versiones, deploys y bloqueos |
| `publisher` | registrar versiones (`keel create-version`) |
| `deployer` | desplegar (`keel deploy`, `rollback`, `promote`) |
| `maintainer` | bloquear y desbloquear scopes; en el admin, agregar y desvincular scopes y rotar el token de CI de la app |
| `admin` | todo: miembros, tokens de todos, crear y eliminar apps, auditoría |

### Permisos por repo y scope

En **Miembros**, un admin puede dar permisos con patrones `*`, p. ej. repo `acme/*` y patrón de scope `prod*` → `viewer`:

- suben o bajan el rol base donde coinciden;
- gana el permiso más específico y, si empatan, el rol más bajo;
- a un `admin` nunca se le baja.

Ejemplo: `deployer` en `stg`, `viewer` en `prod`. Si la API niega algo responde `403` con el rol y la acción; la CLI lo muestra como `forbidden` (33).

```bash
keel whoami     # tu rol, permisos por app y scope, y el rol máximo de tu token
```

## Autenticación de la API: `KEEL_API_AUTH`

| Valor | Efecto |
| --- | --- |
| `optional` (por defecto) | Las llamadas sin token actúan con `KEEL_ANONYMOUS_ROLE` |
| `required` | Toda la API, salvo `/health` y `/ci-result`, pide token; cada deploy guarda quién lo pidió (`requestedBy`) |

`KEEL_ANONYMOUS_ROLE` es el rol de las llamadas sin token: `none`, `viewer`, `publisher` o `deployer` (por defecto `deployer`, como antes de que existieran los roles).

> Con `optional`, cualquiera que alcance la API puede pedir un deploy con el rol anónimo (solo se ejecuta si el CI de ese commit pasó). **Los roles solo protegen de verdad con `required`.** Pásate a `required` en cuanto todos tengan su token.

`/ci-result` usa el token de CI de la app, no un token personal, por eso sigue abierto con `required`.
