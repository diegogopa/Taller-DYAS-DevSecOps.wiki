# Reflexión final

## ¿Qué diferencia hay entre un hallazgo de SAST, uno de SCA y uno del escaneo de la imagen?

- **SAST** analiza **nuestro código fuente**. Ejemplo en el taller: CodeQL encontró `java/spring-disabled-csrf-protection` (8.8) en `SeguridadConfig.java`. Es una decisión de nuestro código, y la corrección o la justificación (H-01) son nuestras.
- **SCA** analiza las **librerías de terceros** que declaramos. Ejemplo: `commons-text 1.9` con **CVE-2022-42889** en el ejercicio 1. No escribimos el código vulnerable, pero lo incluimos. La corrección es subir la versión.
- **Escaneo de la imagen** analiza **todo lo que quedó dentro del contenedor**: paquetes del sistema operativo base (Ubuntu 24.04 de la imagen de Temurin) y las librerías dentro del `.jar`. Detecta cosas que SCA no ve, como un `openssl` vulnerable en la imagen base, y lo que queda empaquetado de verdad. Por eso en el ejercicio 1 fallaron tanto SCA como Imagen.

En un proyecto como CampusFix (Java + ZXing + Jackson + H2): SAST podría encontrar un SQL armado concatenando texto en el adaptador JDBC; SCA, una versión vieja de Jackson con CVEs de deserialización; y el escaneo de la imagen, un paquete del JRE base sin parchear.

## ¿Por qué Gitleaks revisa todo el historial y no solo los archivos actuales?

Porque Git **no olvida**: un secreto borrado en el commit siguiente sigue en el commit anterior, y cualquiera que clone el repositorio puede recuperarlo con `git log -p`. El ejercicio 2 lo mostró: la llave se agregó y se borró, y Gitleaks la encontró igual. El hallazgo H-D fue más allá: la llave en **otra rama** hizo fallar un PR que no tenía nada que ver. Si el control solo mirara los archivos actuales, daría una falsa sensación de seguridad.

## ¿Por qué el umbral de la imagen es menos estricto que el de las dependencias? ¿Lo endurecerían?

Las dependencias las controlamos directamente: si hay una HIGH con corrección, basta con subir la versión en el `pom.xml`. Los paquetes del sistema operativo de la imagen base dependen de que el proveedor (Eclipse Temurin / Ubuntu) publique una imagen nueva, y exigir 0 HIGH bloquearía despliegues por cosas que el equipo no puede corregir el mismo día. Por eso la imagen solo bloquea las **CRITICAL con corrección**.

En nuestro proyecto **sí lo endureceríamos a HIGH con corrección**, porque hoy el resultado es 0 vulnerabilidades en ambos niveles y hay margen. Lo acompañaríamos de Dependabot para la imagen base (ya configurado) y de un registro con fecha de vencimiento en `docs/seguridad.md` para las excepciones temporales.

## ¿Qué riesgo introduce el runner autohospedado y cómo lo mitigamos?

El runner **ejecuta en nuestra máquina lo que diga el workflow**, con acceso a Docker (que equivale a root en el host). Si alguien pudiera abrir un PR que cambie `runs-on` a `self-hosted`, podría ejecutar comandos en el equipo. Mitigaciones aplicadas:

- Los workflows **nunca usan el runner en Pull Requests**: solo en `main`, en tags y en la reversión manual.
- Repositorio público con **aprobación obligatoria** para los workflows de colaboradores externos.
- `main` protegida con un **ruleset**: ningún cambio al workflow llega sin PR y checks.
- El runner corre como **usuario sin privilegios de administrador** (`digom`) y como servicio.
- El environment `produccion` solo acepta despliegues desde `main` y tags `v*`.
- Los jobs tienen **permisos mínimos** (`contents: read`, `packages: read`).

## ¿Qué cambiaríamos para pasar de despliegue continuo a entrega continua?

Activar **Required reviewers** en el environment `produccion`. Cada ejecución de *Desplegar y verificar* quedaría esperando la aprobación de una persona antes de tocar producción. La imagen seguiría construyéndose, escaneándose, firmándose y publicándose automáticamente, así que cada cambio quedaría *listo para desplegar*, pero alguien decidiría *cuándo*. Opcionalmente se agregaría un environment `pruebas` con despliegue automático para validar antes.

## ¿Qué ataque evita la verificación de la firma que no evita el escaneo de la imagen?

**La sustitución de la imagen en el registro.** Si alguien con una credencial filtrada de GHCR sube una imagen propia con una etiqueta que parece legítima (`sha-...` o `1.1.0`), el escaneo de Trivy la aprobaría si no tiene CVEs conocidas: una puerta trasera en el código de la aplicación no es una vulnerabilidad publicada. Lo que la delata es que **no la firmó `cd.yml` de nuestro repositorio**. Por eso el despliegue verifica la identidad del firmante y despliega por **digest**, que identifica el contenido exacto, en lugar de una etiqueta que se puede mover.

## Conexión con el proyecto del curso

La lección más concreta del taller es que **los controles automáticos atrapan lo que alguien escribió como prueba, y nada más**: el ejercicio 5 pasó todas las pruebas y solo lo detectó el SLO, y Gitleaks dejó pasar una llave por baja entropía. En el proyecto (CampusFix, arquitectura hexagonal) aplicaríamos:

1. Las **reglas de ArchUnit** del ADR de arquitectura hexagonal como pruebas, incluida una que prohíba al dominio depender de `java.net` y `java.sql`.
2. Los **cuatro quality gates** con los mismos scripts en local y en el pipeline.
3. Un **SLO medido después de desplegar**, porque el proyecto ya tiene pruebas de carga en `perf/`.
4. **Secretos solo por variables de entorno**, y la experiencia del hallazgo H-B: verificar el formato de un secreto y saber que cambiar la clave de una base ya inicializada requiere rotarla dentro de la base.
5. Despliegue de **imágenes firmadas por digest** y reversión probada antes de necesitarla.
