# keel

**Español.** keel lleva versiones de tus repos a [Dokploy](https://dokploy.com) desde la terminal, y solo cuando el CI de GitHub pasó. Tiene dos piezas: el servidor keel (API, admin y worker en una imagen, `docker.io/getfoundathyon/keel-api`, una instancia por organización) y la CLI `keel`, un binario en Rust que crea versiones, pide deploys y opera Dokploy con planes que revisa una persona. Los secretos nunca pasan por la línea de comandos ni por un agente.

**English.** keel ships versions of your repos to [Dokploy](https://dokploy.com) from the terminal, and only once GitHub CI has passed. It has two parts: the keel server (API, admin and worker in one image, `docker.io/getfoundathyon/keel-api`, one instance per organization) and the `keel` CLI, a Rust binary that creates versions, requests deploys and operates Dokploy through plans a person reviews. Secrets never go through the command line or through an agent.

Versión actual del servidor / Current server release: **v0.12.0**

## Español

- [[Inicio]]: qué es keel y cómo funciona un deploy
- [[Instalación|Instalacion]]: instalar la CLI, login, organizaciones, actualizar
- [[Desplegar el servidor|Desplegar-el-servidor]]: keel en Dokploy, variables, volumen, Postgres, actualizar
- [[Vincular un repo|Vincular-un-repo]]: `keel init`, secret, variable y workflow de GitHub
- [[Versiones y deploys|Versiones-y-deploys]]: crear, desplegar, promover, rollback, bloquear
- [[Operar Dokploy|Operar-Dokploy]]: lecturas, planes, variables de entorno, Compose, bases
- [[Admin y roles|Admin-y-roles]]: admin, miembros, roles, tokens
- [[Skills para agentes|Skills-para-agentes]]: Claude Code, Codex y Copilot
- [[Solución de problemas|Solucion-de-problemas]]: errores, códigos de salida, casos comunes

## English

- [[Getting Started|Getting-Started]]: what keel is and how a deploy works
- [[Installation]]: installing the CLI, login, organizations, updating
- [[Deploying the Server|Deploying-the-Server]]: keel on Dokploy, variables, volume, Postgres, upgrading
- [[Linking a Repo|Linking-a-Repo]]: `keel init`, GitHub secret, variable and workflow
- [[Versions and Deploys|Versions-and-Deploys]]: create, deploy, promote, roll back, lock
- [[Operating Dokploy|Operating-Dokploy]]: reads, plans, env variables, Compose, databases
- [[Admin and Roles|Admin-and-Roles]]: admin, members, roles, tokens
- [[Agent Skills|Agent-Skills]]: Claude Code, Codex and Copilot
- [[Troubleshooting]]: errors, exit codes, common cases
