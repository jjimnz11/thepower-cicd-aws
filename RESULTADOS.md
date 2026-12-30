# Mis resultados · Sesión 18

He preparado esta entrega a partir de la aplicación y los archivos de trabajo de la sesión. No he copiado como propias las evidencias de otros ensayos.

| Comprobación | Mi estado |
| --- | --- |
| CI en cada push y pull request hacia main | He preparado el workflow; falta ejecutarlo en GitHub |
| Tests automáticos | He incluido la batería de tests; falta ejecutarla en esta copia |
| Imagen Docker y smoke | He incluido la configuración; falta comprobarla |
| Merge bloqueado con tests fallidos | He preparado el check y la configuración de protección; falta activar y demostrar la regla |
| Publicación en ECR | Tengo el workflow; no lo he ejecutado |
| Staging y restricción a main | Tengo el workflow y la plantilla; falta configurarlo y comprobarlo |
| Logs y panel de CloudWatch | Tengo la configuración; no tengo evidencia de ejecución propia |
| Rollback por digest | Tengo el procedimiento; falta realizar el ensayo |
| Retirada de recursos | No he creado recursos de AWS en esta entrega |

## Qué evidencias guardaré

Guardaré la ejecución de tests correctos, una ejecución con el fallo deliberado, la PR con el merge bloqueado y la regla activa de protección. Para AWS guardaré los digests de A y B, las ejecuciones de despliegue y rollback, las respuestas HTTP antes y después y los logs relacionados mediante request_id. No guardaré claves, tokens ni datos personales.
