# Controles de seguridad

## Ejecución en local

Los jobs del pipeline llaman a los mismos scripts, que ejecutan Trivy y Gitleaks como contenedores con versión fija.

| Control | Script | Resultado |
|---------|--------|-----------|
| SCA | `scripts/sca.sh` | `pom.xml`: **0** vulnerabilidades HIGH/CRITICAL con corrección |
| Imagen | `scripts/escaneo-imagen.sh reservas:local` | Ubuntu 24.04 (136 paquetes): **0**; `app.jar`: **0** |
| Secretos | `scripts/secretos.sh` | 4 commits revisados, `no leaks found` |
| SBOM | `scripts/sbom.sh reservas:local` | 223 componentes (85 librerías Java y 136 paquetes del SO) |

![SCA](imagenes/09-sca.png)
![Escaneo de la imagen](imagenes/10-escaneo-imagen.png)
![Gitleaks](imagenes/11-secretos.png)

El SBOM confirma que dentro de la imagen quedó **Tomcat 11.0.26**, la versión corregida que fija el `pom.xml` (hallazgo H-03), y no la vulnerable que trae Spring Boot 4.1.1 por defecto.

![SBOM](imagenes/12-sbom.png)

El SAST (CodeQL) solo corre en GitHub. Encuentra `java/spring-disabled-csrf-protection` (8.8), tratado como riesgo aceptado H-01 porque la API usa HTTP Basic sin cookies de sesión.

## Pull Requests bloqueados

Cada ejercicio se hizo en una rama propia con su Pull Request. Gracias al **ruleset** de `main`, que exige los 5 checks, ninguno se pudo fusionar (el botón *Merge pull request* aparece deshabilitado). Al terminar, los cuatro se cerraron **sin fusionar** y se borraron sus ramas.

### Ejercicio 1: dependencia vulnerable (SCA), PR #5

Se agregó `commons-text 1.9` al `pom.xml`. Fallan **SCA** e **Imagen**: Trivy encuentra **CVE-2022-42889 (CRITICAL)**, *variable interpolation RCE*, corregida en 1.10.0. La imagen también falla porque la librería vulnerable quedó dentro de `app.jar`. Build y pruebas pasan: el código funciona, pero no es seguro.

![PR #5](imagenes/29-ej1-sca.png)

### Ejercicio 2: llave en un archivo de configuración (Gitleaks), PR #6

Se agregó una línea `notificaciones.api-key=<valor aleatorio>` a `application.properties` y se **borró en el commit siguiente**. Aun así falla **Secretos (Gitleaks)**, porque la llave sigue en el historial. Con un secreto real, borrar la línea no basta: hay que **rotarlo** y, si hace falta, reescribir el historial. Ver también el [[hallazgo sobre la entropía y el alcance de Gitleaks|Hallazgos]].

![PR #6](imagenes/30-ej2-secretos.png)

### Ejercicio 3: regla de arquitectura rota (ArchUnit), PR #7

Detalle en [[Arquitectura verificada|Arquitectura-verificada]].

![PR #7](imagenes/31-ej3-archunit.png)

### Ejercicio 4: hallazgo de SAST sin tratar (CodeQL), PR #8

Se borró de `.github/codeql/excepciones-sast.txt` la línea del hallazgo H-01. Falla **SAST (CodeQL)**: el hallazgo de 8.8 queda *pendiente*. Una excepción solo es válida si está registrada en `docs/seguridad.md` con su justificación. Quitarla sin corregir el código deja el pipeline en rojo.

![PR #8](imagenes/32-ej4-sast.png)

## Dependabot

Están activos *Dependency graph*, *Dependabot alerts* y *Dependabot security updates*. Las actualizaciones de versión vienen de `.github/dependabot.yml` (Maven, Docker y Actions). Apenas se subió el repositorio, Dependabot abrió PRs para actualizar Spring Boot (4.1.1 → 4.1.2) y las imágenes base. Algunos, como los que cambian Java 21 por 24 o 26, **no se fusionaron**: una actualización automática también pasa por revisión humana.

![Dependabot](imagenes/17-dependabot.png)
