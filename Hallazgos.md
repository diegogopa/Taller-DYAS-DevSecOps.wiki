# Hallazgos durante el taller

Problemas reales que aparecieron al ejecutar el taller, con su causa y su solución.

## H-A. Java 26 en el equipo

El equipo tenía Java 26 por defecto y el proyecto compila para Java 21 (JaCoCo y Mockito no siempre soportan la versión más nueva). Se descargó **Temurin 21** como zip en `~/.jdks` y se activó solo en la sesión de Git Bash con `JAVA_HOME`, sin cambiar la configuración global. Es la misma versión que usa el pipeline (`setup-java` con `21`).

## H-B. La clave de PostgreSQL no coincidía (primer despliegue)

**Síntoma:** el contenedor `app` quedaba `unhealthy` y en los logs aparecía `FATAL: password authentication failed for user "reservas"`.

**Causa 1:** había un volumen `reservas_datos-postgres` creado en las pruebas locales con la clave del `.env`. PostgreSQL **solo aplica `POSTGRES_PASSWORD` al crear la base**. Con un volumen existente, la clave nueva del secreto de GitHub se ignora.

**Causa 2:** al recrear el volumen, el error siguió. El secreto `POSTGRES_PASSWORD` se había copiado desde Git Bash **con un salto de línea al final**. PostgreSQL tomó la clave sin el salto al inicializar la base, pero la aplicación envió la clave completa, con el salto.

**Solución:** se regeneraron los tres secretos con `openssl rand -hex 20` (solo caracteres alfanuméricos), se pegaron sin salto de línea, se borró el volumen y se re-ejecutó el job.

**Aprendizaje:** rotar la clave de una base de datos ya inicializada no se hace cambiando la variable: hay que cambiarla **dentro** de la base (`ALTER USER`) o recrear el volumen. El pipeline detectó el problema y no dejó una versión rota "desplegada": el job quedó en rojo.

## H-C. Gitleaks no detectó la primera llave del ejercicio 2

**Síntoma:** el PR #6 con la llave `notificaciones.api-key=<32 caracteres hex>` pasó en verde.

**Causa:** la regla `generic-api-key` de Gitleaks solo reporta valores con **entropía ≥ 3.5**. Una cadena hex de 32 caracteres a veces queda por debajo por azar. En una prueba local con Gitleaks 8.30.1, una de cinco llaves hex de ese tamaño no se detectó.

**Solución:** se agregó una llave base64 (entropía de 4.6), que se detecta siempre, y el PR falló como se esperaba.

**Aprendizaje:** **un detector de secretos no detecta el 100 %**. Es una red de seguridad, no un permiso para poner secretos en el código. Se complementa con revisión humana del PR y con la regla de que toda clave llega por variables de entorno.

## H-D. Un secreto en una rama contamina a todo el repositorio

**Síntoma:** el PR #9 del ejercicio 5, que no tenía ningún secreto, falló en **Secretos (Gitleaks)**.

**Causa:** el job descarga el repositorio completo (`fetch-depth: 0`) y Gitleaks revisa la historia de **todas las ramas**. La llave del ejercicio 2 seguía viva en `ejercicio-2-secretos`.

**Solución:** se cerró el PR #6 y se **borró la rama** en GitHub. Con un commit vacío se re-ejecutaron los checks y pasaron.

**Aprendizaje:** un secreto subido a cualquier rama afecta a todo el repositorio y bloquea a todo el equipo. Con un secreto real, además de quitarlo del repositorio (borrar la rama o reescribir el historial), hay que **rotarlo**: ya estuvo expuesto en GitHub.

## H-E. Rekor respondió `409 Conflict` al adjuntar el SBOM

En el primer CD, la firma se subió bien, pero `cosign attest` falló con `409 ... an equivalent entry already exists`: un reintento de cosign chocó con una entrada que ya se había creado en el registro de transparencia. Era un fallo transitorio del servicio externo y se resolvió con *Re-run failed jobs*.
