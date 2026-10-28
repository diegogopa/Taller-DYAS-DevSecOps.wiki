# Reversión

## 1. Reversión en local

Se construyeron `reservas:v1` y `reservas:v2`, se desplegó la v1, luego la v2 (el estado registra `actual = v2` y `anterior = v1`) y se revirtió con `scripts/rollback.sh`. PostgreSQL no se reinició: la reversión cambia la imagen de la aplicación, no el volumen de datos.

![Deploy v1](imagenes/13-deploy-v1.png)
![Deploy v2](imagenes/14-deploy-v2.png)
![Rollback](imagenes/15-rollback.png)

La prueba de humo detecta una versión equivocada y termina con código 1, que es lo que detiene el pipeline:

![Smoke falla](imagenes/16-smoke-falla.png)

## 2. Reversión automática (ejercicio 5)

En `ReservaController.listar` se agregó `Thread.sleep(600)` para simular una consulta lenta. **El Pull Request no lo detecta**: los 11 checks pasan, porque el código es correcto, solo lento.

![PR #9 en verde](imagenes/33a-ej5-pr-verde.png)

Al fusionarlo, el job *Desplegar y verificar* desplegó la versión y la prueba de humo pasó, pero **la prueba de carga incumplió el SLO**: `p(95) = 612.04 ms` (umbral 500 ms). k6 terminó con código 99 y el paso **Reversión automática** volvió a desplegar la imagen anterior.

![SLO incumplido](imagenes/33-ej5-slo-falla.png)

Después del despliegue fallido, el sistema volvió a responder con la versión sana:

![Versión restaurada](imagenes/35-ej5-version-restaurada.png)

La corrección definitiva fue un `git revert` del commit lento mediante el PR #10. Su CD terminó **todo en verde**, con el SLO de nuevo dentro del umbral.

![CD del revert](imagenes/36-revert-cd-verde.png)

## 3. Reversión manual desde GitHub

*Actions → CD → Run workflow* con el tag `1.1.0`. Solo corre el job **Reversión manual**: valida el tag, **verifica la firma** de esa imagen, la despliega y ejecuta la prueba de humo, todo en 31 segundos.

![Reversión manual](imagenes/37-reversion-manual.png)
![Versión después de la reversión manual](imagenes/38-reversion-manual-version.png)
