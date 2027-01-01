# Mis resultados · Sesión 18

He contrastado los requisitos con mis archivos, ejecuciones y respuestas reales. He completado el ensayo de AWS el 31/12/2026 y he actualizado el cierre de la entrega el 01/01/2027.

| Requisito | Qué he comprobado | Mi evidencia |
| --- | --- | --- |
| CI en cada push o pull request | He ejecutado ambos eventos con resultado correcto | `ci-push-correcto.json`, `ci-pr-correcta.json` |
| Bloqueo del merge si fallan los tests | He obtenido 2 fallos y el estado BLOCKED; he cerrado la PR sin integrarla | `ci-pr-fallo.log`, `pr-fallo-bloqueada.json`, `proteccion-main.json` |
| Tests automáticos sin APIs de pago | He comprobado entradas, respuestas y fallos con simulaciones; mi versión final pasa 27 tests | `tests-finales.txt` |
| Análisis, dependencias e imagen Docker | He superado el lock, Ruff, cfn-lint, build y smoke | `ci-pr-correcta.log`, `docker-smoke.txt` |
| Acciones fijadas a SHA verificados | He verificado los cuatro commits completos | `acciones-verificadas.txt`, workflows |
| Publicación solo tras validar main | He repetido los checks y probado la imagen antes de publicarla en ECR | `publicacion-A.json`, `publicacion-B.json`, `publicacion-C.json` |
| Despliegue manual por digest | He desplegado desde main sin reconstruir la imagen | `despliegue-A.log`, `despliegue-B.log` |
| OIDC y aislamiento de las PR | He usado credenciales temporales y he comprobado sub y audiencia | `oidc-main.log`, `oidc-comprobado.txt` |
| Staging limitado a main | He obtenido un rechazo desde una rama distinta | `staging-rama-rechazada-anotaciones.json` |
| Logs, error y panel de latencia | He localizado el error por request_id y consultado métricas reales | `cloudwatch-errores.json`, `cloudwatch-consulta.json`, imágenes del panel |
| Rollback y verificación del endpoint | He recuperado el digest A y obtenido 200 en salud y en la consulta | `rollback-A.log`, `aws-rollback-A-respuesta.json` |
| Plan de despliegue y protección de datos | He explicado despliegue progresivo, compatibilidad y restauración | `README.md` |
| Retirada de recursos | He comprobado los dos stacks eliminados y la ausencia de logs, panel y alarma | `retirada-recursos.json` |

## Qué he observado en el ensayo

He obtenido **500** en B con request_id `ebbde184-2c3a-40b2-9bdf-112e6c766dfd`. Tras el rollback he obtenido **200** con request_id `720fac61-9725-4dba-aa0c-af76b7a66056` y el mismo digest de A.

En la consulta guardada de CloudWatch he contado dos respuestas 500 de B y un p95 de 1,7 ms para ese grupo. He medido una muestra pequeña en modo demo; no la presento como una medida de rendimiento de un modelo real.

![Mi panel de peticiones y errores](evidencias/cloudwatch-errores.png)

![Mi panel de latencia](evidencias/cloudwatch-latencia.png)

## Cómo he comprobado la corrección

Mi batería inicial tenía 23 tests. Al añadir la funcionalidad de B pasé a 24, pero seguía faltando la prioridad baja. Al añadir el test de las tres prioridades he obtenido primero **1 fallo y 26 tests correctos**. Después de corregir el plazo de baja a 72 horas he obtenido **27 tests correctos**.

Conservo `regresion-baja-antes.txt` y `tests-finales.txt` para mostrar el antes y el después. He integrado la corrección de [mi PR #5](https://github.com/jjimnz11/thepower-cicd-aws/pull/5).

## Mis ejecuciones principales

- [CI correcto de la PR](https://github.com/jjimnz11/thepower-cicd-aws/actions/runs/52827315240).
- [CI con el fallo deliberado](https://github.com/jjimnz11/thepower-cicd-aws/actions/runs/52827689618) y [PR de prueba cerrada sin merge](https://github.com/jjimnz11/thepower-cicd-aws/pull/2).
- [Publicación A](https://github.com/jjimnz11/thepower-cicd-aws/actions/runs/52963174330) y [despliegue A](https://github.com/jjimnz11/thepower-cicd-aws/actions/runs/52964150535).
- [Publicación B](https://github.com/jjimnz11/thepower-cicd-aws/actions/runs/52964341944) y [despliegue B](https://github.com/jjimnz11/thepower-cicd-aws/actions/runs/52964736631).
- [Rollback a A](https://github.com/jjimnz11/thepower-cicd-aws/actions/runs/52965211034).

He conservado los archivos locales por si los logs de GitHub dejan de estar disponibles al terminar su periodo de retención. Los registros de los stacks describen el ensayo histórico; el estado final está en `retirada-recursos.json`. Mantengo activo el CI y he pausado los workflows de AWS tras retirar el laboratorio.
