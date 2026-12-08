# Changelog

Todos los cambios relevantes de `task-manager-ci` se documentan en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto
sigue [Versionado Semántico](https://semver.org/lang/es/).

## [2.0.1] - 2026-12-08

#### Corregido
- Publicación de la imagen `db` en GHCR desde CircleCI, que fallaba con `error from registry: denied`: ambas imágenes se vinculan al repositorio con la etiqueta `org.opencontainers.image.source` (en `db/Dockerfile` y en el `docker build` de `publish-ghcr`) y se construyen con `--provenance=false`.

#### Cambiado
- `CHANGELOG.md`: fecha de la versión 1.0.0 corregida al 2026-11-07, día del merge de la Entrega 1.

## [2.0.0] - 2026-12-08

### Entrega 3 — Plataforma integrada de Integración Continua (Docker + Jenkins + GitHub Actions + CircleCI + GHCR)

#### Agregado
- `db/Dockerfile` basado en `postgres:17.11-alpine3.24` para construir la imagen propia `task-manager-db:local` y etiquetarla por build.
- Pipeline de **CircleCI** (`.circleci/config.yml`) como segundo servicio de CI en la nube (reemplazo de Codeship):
  - Job `lint-test`: `ruff check`, `ruff format --check` y `pytest` con reporte JUnit.
  - Job `docker-smoke`: construcción de ambas imágenes (`api` y `db`), arranque de Docker Compose y verificación con `scripts/smoke_test.py`.
  - Job `publish-ghcr`: publicación automática en GitHub Container Registry (`ghcr.io/juliandzm/integracion-continua/api` y `/db`) en cada push a `main`.
- `CHANGELOG.md` con historial consolidado y etiquetas semánticas (`v1.0.0`, `v1.1.0`, `v2.0.0`).

#### Cambiado
- `docker-compose.yml`: el servicio `db` ahora construye desde `./db` (`task-manager-db:local`), atendiendo la retroalimentación de la Entrega 2.
- `Jenkinsfile`: la etapa `Build` construye y etiqueta ambas imágenes (`task-manager-api:${BUILD_NUMBER}` y `task-manager-db:${BUILD_NUMBER}`).
- `jenkins/casc/jenkins.yaml`: actualizado al repositorio `https://github.com/juliandzm/integracion-continua.git` y mensaje del sistema para Entrega Final.
- `.github/workflows/ci.yml`: ahora construye ambas imágenes (`api` y `db`) con caché de Buildx antes del smoke test.
- `README.md`: actualizado con enlaces a `juliandzm/integracion-continua`, CircleCI, GHCR y `CHANGELOG.md`.

## [1.1.0] - 2026-11-21

### Entrega 2 — Integración continua con Jenkins

#### Agregado
- `Jenkinsfile` declarativo con etapas `Checkout`, `Build`, `Lint`, `Unit Test` (JUnit + cobertura >= 90 %), `Integration Test` y bloque `post` con limpieza de volúmenes e imágenes temporales.
- Infraestructura de Jenkins como código en `jenkins/`: `Dockerfile` (`jenkins/jenkins:lts-jdk21` + Docker CLI/Buildx/Compose), `docker-compose.yml` con volumen persistente `jenkins_home`, `plugins.txt` y `casc/jenkins.yaml` (JCasC + Job DSL con Poll SCM `H/2 * * * *`).
- `api/Dockerfile.test` y `api/Dockerfile.test.dockerignore` para ejecutar `ruff` y `pytest` dentro de contenedores aislados.
- `scripts/smoke_test.py` para verificar resolución DNS por nombre de servicio (`db`, `api`), `/health`, flujo CRUD de ida y vuelta y reglas de negocio.

#### Corregido
- Ciclo de fallo y corrección en pruebas unitarias (cálculo de porcentaje de avance en reportes).
- Ciclo de fallo y corrección en prueba de integración (`DB_HOST=database` restaurado a `DB_HOST=db`).
- Nombre fijo del volumen `jenkins_home` y filtrado de imágenes mostradas en el stage `Build`.

## [1.0.0] - 2026-11-07

### Entrega 1 — Contenedores Docker comunicados y GitHub Actions

#### Agregado
- API REST de gestión de proyectos y tareas en Python 3.12, FastAPI, SQLAlchemy 2.0, psycopg 3, Alembic y Pydantic v2 (`api/`).
- Endpoints `/health`, `/projects`, `/tasks`, `/tasks/{id}/status` y `/reports/projects/{id}/summary` con 246 pruebas unitarias y cobertura del 100 %.
- `api/Dockerfile` multi-etapa con imagen fija `python:3.12.16-slim-trixie`, usuario no root (`app`, UID 10001) y `.dockerignore`.
- `docker-compose.yml` con servicios `api` y `db` (`postgres:17.11-alpine3.24`), red bridge `tasks-net`, volumen `tasks-db-data`, healthchecks y `depends_on: service_healthy`.
- `.env.example` y exclusión de `.env` en `.gitignore`.
- Flujo inicial de **GitHub Actions** (`.github/workflows/ci.yml`) con lint, pruebas unitarias, build Docker y smoke test.

[2.0.1]: https://github.com/juliandzm/integracion-continua/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/juliandzm/integracion-continua/compare/v1.1.0...v2.0.0
[1.1.0]: https://github.com/juliandzm/integracion-continua/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/juliandzm/integracion-continua/releases/tag/v1.0.0
