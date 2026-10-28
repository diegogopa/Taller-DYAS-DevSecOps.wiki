# Cadena de suministro y métricas DORA

## SBOM y firma

- Cada imagen publicada lleva su **SBOM** en CycloneDX, como artefacto del run y adjunto a la imagen en GHCR como atestación firmada.
- El job *Publicar* **firma el digest** con cosign, sin llaves: Sigstore emite un certificado de corta duración a partir del token OIDC del workflow.
- Antes de cada despliegue, incluida la reversión manual, `scripts/verificar-firma.sh` comprueba que la firma la hizo `cd.yml` de **este** repositorio desde `main` o un tag `vX.Y.Z`. Solo así se despliega, y siempre por digest.

En los logs de *Desplegar y verificar* y de *Reversión manual* se ve el paso **Verificar la firma de la imagen** en verde ([[Despliegue|Despliegue]] y [[Reversión|Reversion]]). En GHCR aparecen las entradas `sha256-...` de la firma y la atestación ([[ver captura|Despliegue]]).

## Métricas DORA

`dora.yml` ejecutado a mano sobre las últimas 50 ejecuciones de `cd.yml`. Contó 4 despliegues: 3 exitosos y 1 fallido.

![DORA](imagenes/39-dora.png)

| Métrica | Valor | Interpretación |
|---------|-------|----------------|
| Frecuencia de despliegue | 3 despliegues exitosos por semana | Merge de integrantes, tag `v1.1.0` y revert del ejercicio 5. |
| Tiempo de espera de los cambios (mediana) | 16 min | Del commit a producción. Casi todo es CI: CodeQL (unos 3 min) y la construcción y escaneo de la imagen. |
| Tasa de fallos de los cambios | 25 % | El despliegue del ejercicio 5, provocado a propósito, que el SLO detectó. |
| Tiempo de restauración (mediana) | 12 min | Desde el despliegue fallido hasta que el revert quedó desplegado. Los usuarios no estuvieron expuestos esos 12 minutos: la reversión automática restauró la versión sana en segundos. Los 12 min son lo que tardó la corrección definitiva en pasar por el pipeline. |

> **Para discutir.** Subir el umbral de cobertura alarga el pipeline y **empeora el tiempo de espera de los cambios**. Una prueba de carga en el pipeline que detecta un problema antes de producción **mejora la tasa de fallos** y el tiempo de restauración: el ejercicio 5 lo muestra, porque el fallo se detectó y se revirtió dentro del mismo job.
