English: [[Getting Started|Getting-Started]]

# Inicio

keel hace versiones y deploys a [Dokploy](https://dokploy.com) desde la terminal, condicionados a que el CI de GitHub pase.

- **Servidor keel** (self-hosted, una instancia por organización): API, admin y worker en una sola imagen, `docker.io/getfoundathyon/keel-api` (release actual **v0.12.0**). Encola cada deploy, espera a que la GitHub Action avise que el CI pasó y entonces despliega la imagen en Dokploy.
- **CLI `keel`** (Rust, un solo binario para Linux, macOS y Windows): crea versiones (tags semver), pide deploys, los sigue y además opera Dokploy directamente con planes que aprueba una persona.

## Cómo funciona un deploy

```text
keel create-version v1.4.0   →  tag + push  →  GitHub Action: test, build, push ghcr.io/<owner>/<repo>:v1.4.0
keel deploy -s prod -v v1.4.0 →  POST /api/deploys          (queda en waiting_ci)
GitHub Action (último job)    →  POST /api/ci-result        (ci_passed / ci_failed)
worker de keel                →  Dokploy: imagen :v1.4.0 + deploy  →  deployed / deploy_failed
```

keel nunca consulta a GitHub: la única señal de que el CI terminó es la llamada de la Action a `/api/ci-result`. Si la Action termina antes de que alguien ejecute `keel deploy`, keel ya tiene el resultado guardado y despliega de inmediato.

Estados de un deploy:

```text
waiting_ci → ci_passed → deploying → deployed
```

con salidas `ci_failed` (el CI falló, no se despliega nada), `deploy_failed` (el CI pasó pero Dokploy falló) y `expired` (el CI no avisó dentro de `KEEL_CI_EXPIRY_MINUTES`).

## Palabras que usa keel

| Palabra | Qué es |
| --- | --- |
| **app** | Un repo de GitHub vinculado a keel. Versiones, deploys y el token de CI pertenecen a una app |
| **scope** | Un destino de deploy de la app (`prod`, `stg`…), un alias de un Application o Compose de Dokploy. Se elige con `-s/--scope` |
| **servicio** | Solo lo que vive en Dokploy: aplicaciones, Composes y bases de datos. Un servicio puede ser o no un scope de keel |
| **plan** | Un cambio a Dokploy descrito, validado y guardado, que caduca y se aplica una sola vez con su token de aprobación |

Desde el servidor v0.7.0 el servidor y la CLI usan estos mismos nombres (antes el admin llamaba "scope" a la app y "servicio" al scope). La API sigue aceptando los nombres anteriores.

## Las dos mitades de la CLI

- **Versiones y deploys** pasan por el servidor keel: `create-version`, `versions`, `deploy`, `promote`, `rollback`, `lock`/`unlock`, `scopes`, `deploys`, `changes`, `status`, `logs`. Ver [[Versiones y deploys|Versiones-y-deploys]].
- **Operar Dokploy** usa tu propia API key de Dokploy: lecturas redactadas (`get …`, `env diff`, `compose diff`) y cambios solo mediante planes (`plan …` → `apply`). Ver [[Operar Dokploy|Operar-Dokploy]].

## Reglas de seguridad

> - **Los tokens nunca van en la línea de comandos.** `keel login` pide el token personal sin eco (o lo lee de `KEEL_TOKEN`); el token de CI pasa al secret de GitHub por el stdin de `gh`.
> - **Los valores nunca se imprimen.** Las lecturas muestran claves y largos, nunca valores; los logs salen redactados; `env diff` compara hashes en memoria; `env-copy` copia sin que el valor pase por la terminal.
> - **Los planes los aprueba una persona.** Cada cambio a Dokploy es un plan que caduca y se aplica una vez con su token de aprobación. No hay borrados.
> - **Un scope de keel se despliega solo con keel**, nunca con un redeploy de Dokploy (`keel_managed`).

## Por dónde empezar

1. [[Desplegar el servidor|Desplegar-el-servidor]] (una vez por organización).
2. [[Instalación|Instalacion]] de la CLI y `keel login`.
3. [[Vincular un repo|Vincular-un-repo]] con `keel init`.
4. [[Versiones y deploys|Versiones-y-deploys]]: `keel create-version v1.0.0 -d stg --wait`.
