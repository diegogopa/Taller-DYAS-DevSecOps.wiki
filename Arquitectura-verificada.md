# Arquitectura verificada

## Pruebas y cobertura

`mvn -B verify` (Java 21): **60 pruebas unitarias**, **4 de integración** con PostgreSQL en Testcontainers y `All coverage checks have been met`.

![mvn verify](imagenes/01-mvn-verify.png)

El reporte de JaCoCo muestra el paquete `dominio` con **100 % de líneas** (71/71) y 95 % de ramas, por encima del umbral de 80 % configurado en el `pom.xml` (`jacoco.cobertura.dominio`).

![JaCoCo](imagenes/03-jacoco.png)

## Reglas de ArchUnit (funciones de aptitud)

| Regla | Qué verifica |
|-------|--------------|
| `dominioNoDependeDeCapasExternas` | El dominio no usa `aplicacion`, `adaptadores` ni `configuracion`. |
| `dominioNoDependeDeFrameworks` | El dominio no usa Spring, JPA, Hibernate, Bean Validation ni Jackson. |
| `aplicacionSoloDependeDelDominioYDeSusPuertos` | La aplicación solo usa el dominio, sus puertos y `java.*`. |
| `adaptadoresAisladosEntreSi` | Los adaptadores dependen hacia adentro y no se conocen entre sí. |

### Ejecución en verde

![ArchUnit en verde](imagenes/04-archunit-verde.png)

### Ejecución en rojo (ejercicio 3)

En `Reserva.java` se reemplazó la validación de `registradaPor` por `StringUtils.hasText(...)` de Spring. El código compila y las pruebas de negocio pasan, pero **falla el job de Build** porque el dominio ahora depende de un framework. El job de Imagen queda *skipped* porque depende del build. El merge queda bloqueado.

![PR #7 bloqueado por ArchUnit](imagenes/31-ej3-archunit.png)

La recuperación consistió en cerrar el PR sin fusionar: `main` nunca recibió el cambio.

## SLO con k6

El SLO está escrito como umbrales en `perf/slo.js`: **p95 < 500 ms**, **errores < 1 %** y **checks > 99 %**, con 20 iteraciones por segundo durante 30 segundos.

### En local (en verde)

| Umbral | Resultado |
|--------|-----------|
| `p(95) < 500 ms` | **21.86 ms** ✓ |
| `http_req_failed < 1 %` | **0.00 %** ✓ |
| `checks > 99 %` | **100 %** (856/856) ✓ |

![SLO en local](imagenes/08-slo.png)

### Contra el entorno desplegado

El job *Desplegar y verificar* ejecuta la misma prueba contra el sistema desplegado por el pipeline y publica el artefacto `reporte-slo`. En los despliegues sanos pasa en verde ([[ver Despliegue|Despliegue]]). En el ejercicio 5 falló a propósito ([[ver Reversión|Reversion]]).

> **Para discutir: ¿qué regla escribiríamos en otra arquitectura?** En una arquitectura en capas: `layeredArchitecture()` con *presentación → servicio → persistencia*, prohibiendo que la persistencia dependa de la presentación y que la presentación acceda directo a los repositorios. En microservicios: que ningún paquete de un servicio importe clases de otro (la comunicación va por la API), y que los DTO de los contratos vivan en un módulo propio.
