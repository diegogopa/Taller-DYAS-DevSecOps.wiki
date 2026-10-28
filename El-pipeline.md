# El pipeline

```text
Push a una rama / Pull Request ──► ci.yml (5 jobs)
Push a main / tag vX.Y.Z ──► cd.yml: CI ──► Publicar en GHCR (SBOM + firma) ──► Desplegar en el runner ──► si falla: reversión automática
```

`ci.yml` corre en cada push a una rama distinta de `main` y en cada Pull Request. En `main` y en los tags lo ejecuta `cd.yml` como primera etapa, para no correrlo dos veces.

## Jobs de `ci.yml`

| Job | Qué hace | Umbral (detiene el pipeline cuando...) |
|-----|----------|------------------------------------------|
| **Build, pruebas, cobertura y arquitectura** | `mvn compile`, las reglas de ArchUnit y `mvn verify`: 60 pruebas unitarias, 4 de integración con PostgreSQL real (Testcontainers) y cobertura con JaCoCo. | No compila, falla una prueba, se viola una de las 4 reglas de arquitectura o la cobertura de líneas del paquete `dominio` es menor a **80 %**. |
| **SAST (CodeQL)** | Analiza el código fuente propio sin ejecutarlo. `scripts/umbral-sast.sh` lee el reporte SARIF y descuenta las excepciones registradas en `.github/codeql/excepciones-sast.txt`. | Hay un hallazgo con severidad **≥ 7.0** sin tratar. |
| **SCA (dependencias con Trivy)** | `scripts/sca.sh` revisa las librerías del `pom.xml` contra la base de CVEs. | Hay una dependencia con una vulnerabilidad **HIGH o CRITICAL con corrección disponible**. |
| **Secretos (Gitleaks)** | `scripts/secretos.sh` revisa **todos los commits** del historial (`fetch-depth: 0`). | Hay **un** secreto en cualquier commit. |
| **Imagen Docker y escaneo (Trivy)** | Valida `docker-compose.yml`, construye la imagen, la escanea (sistema operativo y `app.jar`) y genera el SBOM. | Hay una vulnerabilidad **CRITICAL con corrección** disponible. |

## Jobs de `cd.yml`

| Job | Qué hace |
|-----|----------|
| **CI** | Llama a `ci.yml` completo (`workflow_call`). |
| **Publicar la imagen en GHCR** | Construye, vuelve a escanear y publica `ghcr.io/diegogopa/taller-dyas-devsecops` con dos etiquetas: la versión (`1.0.0`, o `1.1.0` en el tag) y `sha-<commit>`. Firma el **digest** con cosign (sin llaves, con el token OIDC del workflow) y adjunta el SBOM como atestación. Es el único job con `packages: write` e `id-token: write`. |
| **Desplegar y verificar** | Corre en el runner autohospedado y usa el environment `produccion`: verifica la firma, despliega **por digest** con `scripts/deploy.sh`, ejecuta la prueba de humo y la prueba de carga del SLO con k6. Si algo falla, ejecuta `scripts/rollback.sh`. |
| **Reversión manual** | Con *Run workflow* y un tag: verifica la firma de esa imagen, la despliega y ejecuta la prueba de humo. |

Los umbrales viven **en el repositorio** (`pom.xml`, `perf/slo.js`, `scripts/`), no en la configuración de GitHub. Por eso el resultado es el mismo en local y en el pipeline: si `scripts/sca.sh` falla en el equipo, también falla en GitHub.

## Primera ejecución

Al subir el repositorio corrió **CD #1**: los 5 jobs de CI en verde y la imagen publicada. El job de despliegue quedó omitido porque todavía no existía la variable `DESPLIEGUE`.

![CD #1 con CI en verde](imagenes/02-ci-verde.png)

> La primera vez, *Publicar la imagen en GHCR* falló con un `409 Conflict` de Rekor (el registro de transparencia de Sigstore) al adjuntar el SBOM. Fue un fallo temporal del servicio externo y se resolvió con *Re-run failed jobs*.
