# Despliegue continuo

## Sistema en local con Docker Compose

`docker compose up -d --build` levanta la API y PostgreSQL, los dos `healthy`. La app corre como `uid=10001(reservas)` y PostgreSQL solo se publica en `127.0.0.1:5433`.

![compose ps](imagenes/05-compose-ps.png)

Prueba de la API: `401` sin credenciales, reserva creada con el usuario GESTOR y consultada con el usuario CONSULTA.

![API](imagenes/06-api.png)
![Prueba de humo](imagenes/07-smoke-test.png)

## Runner autohospedado

Se registró en **Ubuntu (WSL2)** con la etiqueta `dyas`, usando el Docker Desktop del equipo (integración WSL), y se instaló como **servicio systemd** con el usuario `digom`, que no es administrador. Antes hubo que instalar la dependencia `libicu` con `./bin/installdependencies.sh`.

![Runner](imagenes/18-runner.png)

Como el repositorio es **público**, se exige aprobación para los workflows de cualquier colaborador externo. Además, los workflows nunca usan el runner en Pull Requests: solo en `main`, en tags y en la reversión manual.

![Aprobación de forks](imagenes/19-aprobacion-forks.png)

## Environment `produccion`

- Despliegue permitido solo desde `main` y desde tags `v*`.
- **3 secretos**: `POSTGRES_PASSWORD`, `GESTOR_CLAVE` y `CONSULTA_CLAVE`, generados con `openssl rand -hex 20`. Sus valores no son visibles.
- **5 variables**: `POSTGRES_DB`, `POSTGRES_USER`, `GESTOR_USUARIO`, `CONSULTA_USUARIO` y `APP_URL`.
- Sin *Required reviewers*: es **despliegue continuo**.

![Environment secretos](imagenes/20a-environment-secretos.png)
![Environment variables](imagenes/20b-environment-variables.png)

La variable de repositorio `DESPLIEGUE = activo` habilita los jobs del runner.

![Variable DESPLIEGUE](imagenes/21-variable-despliegue.png)

## Ruleset de `main`

`proteger-main`, activo sobre la rama por defecto: exige Pull Request, **los 5 checks obligatorios**, bloquea force pushes y deletions.

![Ruleset](imagenes/23-ruleset.png)

> **Aprobaciones requeridas: 0.** El taller pide 1, pero se trabajó de forma individual y GitHub no permite aprobar los propios Pull Requests. Con 1 aprobación no se habría podido fusionar ningún cambio. En un equipo real se dejaría en 1 o más.

## Primer despliegue (PR #4 → CD #2)

El PR que agrega `integrantes.txt` pasó los 11 checks (5 jobs × `push` y `pull_request`, más la ausencia de conflictos).

![PR #4](imagenes/22-pr-checks.png)

Al fusionarlo, CD #2 terminó en **Success**. Al principio falló el despliegue por un problema con la clave de PostgreSQL ([[ver Hallazgos|Hallazgos]]), que se corrigió.

![CD verde](imagenes/24-cd-verde.png)

En el job *Desplegar y verificar* pasan la verificación de la firma, el despliegue por digest, la prueba de humo y el SLO. La reversión automática queda omitida.

![Pasos del despliegue](imagenes/25-desplegar-pasos.png)

`/actuator/info` responde la versión exacta desplegada por el pipeline: `1.0.0+sha.6b52e6e`.

![actuator info](imagenes/26-actuator-info.png)

## Imagen en GHCR

Cada versión tiene dos etiquetas: la versión (`1.0.0`) y `sha-6b52e6e`, que es inmutable y la que se despliega. Las entradas `sha256-...` no son imágenes de la aplicación: son la **firma** de cosign y el **SBOM adjunto** como atestación.

![GHCR](imagenes/27-ghcr.png)

## Versión publicada con tag

```bash
git tag v1.1.0 && git push origin v1.1.0
```

El pipeline publicó la imagen `1.1.0` y la desplegó. El job quedó en espera mientras el equipo estaba apagado y se ejecutó solo al encender Ubuntu.

![v1.1.0](imagenes/28-tag-v1.1.0.png)
