# Taller de DevSecOps y Despliegue Continuo

**Curso:** Diseño y Arquitectura de Software, Universidad de La Sabana (2026)

## Integrantes

| Nombre | Correo institucional |
|--------|----------------------|
| Diego Gomez | diegogopa@unisabana.edu.co |

> El taller se realizó de forma individual.

## Propósito

Construir un pipeline de **entrega continua y segura** con GitHub Actions para un servicio Java 21 + Spring Boot 4.1 con arquitectura hexagonal y PostgreSQL. Un cambio solo llega a producción si compila, pasa las pruebas, respeta las reglas de arquitectura (ArchUnit), no introduce vulnerabilidades ni secretos (CodeQL, Trivy y Gitleaks), fue construido **y firmado** por el propio pipeline y cumple el SLO una vez desplegado. Si algo falla después de desplegar, el sistema vuelve solo a la versión anterior.

## Enlaces

- Repositorio: https://github.com/diegogopa/Taller-DYAS-DevSecOps
- Ejecuciones del pipeline: https://github.com/diegogopa/Taller-DYAS-DevSecOps/actions
- Imagen publicada en GHCR: https://github.com/diegogopa/Taller-DYAS-DevSecOps/pkgs/container/taller-dyas-devsecops

## Entorno utilizado

| Componente | Versión / detalle |
|------------|-------------------|
| JDK | Temurin 21.0.12.1 (instalado aparte; el equipo tenía Java 26 por defecto) |
| Maven | 3.9.16 |
| Docker Desktop | Engine 29.7.2 con integración WSL2 |
| Runner autohospedado | Ubuntu en WSL2, servicio systemd, etiqueta `dyas` |
| Terminal | Git Bash para los scripts y Ubuntu para el runner |

## Contenido

1. [[El pipeline|El-pipeline]]: jobs de CI y CD y sus umbrales
2. [[Arquitectura verificada|Arquitectura-verificada]]: pruebas, cobertura, ArchUnit y SLO
3. [[Controles de seguridad|Controles-de-seguridad]]: controles en local y los cuatro PRs bloqueados
4. [[Despliegue|Despliegue]]: runner, environment, ruleset y despliegue continuo
5. [[Reversión|Reversion]]: reversión local, automática (ejercicio 5) y manual
6. [[Cadena de suministro y DORA|Cadena-de-suministro-y-DORA]]: SBOM, firma y métricas DORA
7. [[Hallazgos durante el taller|Hallazgos]]: problemas reales que aparecieron y cómo se resolvieron
8. [[Reflexión final|Reflexion-final]]
