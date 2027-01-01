# Sesión 18 · Mi pipeline de CI/CD

## Qué he realizado

He automatizado las pruebas, la construcción y el despliegue de una API de incidencias con FastAPI. He comprobado que un cambio con tests fallidos no puede integrarse en `main`. También he publicado imágenes en ECR, desplegado en ECS/Fargate, localizado un error en CloudWatch y recuperado la imagen anterior sin reconstruirla.

He trabajado en [mi repositorio](https://github.com/jjimnz11/thepower-cicd-aws). Mis pruebas y pull requests pertenecen a ese repositorio. He guardado los resultados completos en `evidencias/` y los resumo en [RESULTADOS.md](RESULTADOS.md).

He terminado el ensayo y retirado sus recursos de AWS. Mantengo activos el CI y la protección de `main`. He desactivado los workflows de publicación, despliegue y diagnóstico del laboratorio para evitar ejecuciones contra recursos retirados. Conservo el código y las evidencias; no necesito mantener una API encendida para demostrar el resultado.

## Cómo funciona mi aplicación

Recibo una incidencia ficticia en `POST /clasificar` y devuelvo categoría, prioridad, respuesta, versión e identificador de petición. En la versión final también devuelvo el plazo de atención: 4 horas para prioridad alta, 24 para media y 72 para baja. Consulto `GET /health` para comprobar el estado, el modo y la versión.

He realizado el ensayo en `API_MODE=demo`, sin llamadas de pago. Para el modo real utilizo `OPENROUTER_MODEL`, `OPENROUTER_PROVIDER` y `OPENROUTER_API_KEY` como configuración externa. En staging puedo entregar la clave mediante Secrets Manager. No incluyo secretos en el repositorio ni en la imagen.

## Cómo ejecuto el CI y bloqueo el merge

He configurado `CI` para cada push y cada pull request hacia `main`, además de permitir su ejecución manual. Para un commit local necesito hacer push antes de que GitHub lo compruebe.

Instalo las dependencias con `uv sync --locked`, contrasto `requirements.lock` con el lock, ejecuto Ruff, valido las plantillas con cfn-lint y lanzo pytest. Después construyo la imagen Docker, arranco un contenedor y compruebo salud, clasificación y rechazo de una entrada vacía.

Utilizo dobles y transportes simulados para probar respuestas válidas, entradas incorrectas y errores del proveedor. Mi versión final supera **27 tests**. He fijado las acciones externas a commits completos de 40 caracteres y he verificado su existencia.

He activado la protección de `main` con pull request obligatoria, rama actualizada y el check **`CI obligatoria`**, vinculado a GitHub Actions. Aplico la regla también a administradores; no permito force pushes ni borrar `main`. El check final falla si las comprobaciones anteriores no terminan correctamente.

En [mi PR de prueba #2](https://github.com/jjimnz11/thepower-cicd-aws/pull/2) he introducido un fallo que ocultaba el error del proveedor devolviendo una respuesta aparentemente correcta. He obtenido **2 tests fallidos y 21 correctos**, y he guardado el estado **`BLOCKED`** en `evidencias/pr-fallo-bloqueada.json`. Después he cerrado esa PR sin integrarla. La PR aparece cerrada actualmente; el archivo conserva el estado observado durante la prueba.

## Cómo publico y despliego

Después de integrar un cambio en `main`, he repetido las comprobaciones sobre ese commit. Solo al superarlas he construido y probado la imagen que he publicado en ECR. He registrado su digest y he utilizado ese identificador para desplegarla en staging, sin reconstruirla.

He ejecutado `desplegar-staging.yml` manualmente desde `main`. He comprobado el digest real de la tarea, `/health`, una clasificación válida y la validación de entrada. He limitado el environment `staging` a `main` y he demostrado que una rama de prueba queda rechazada antes de ejecutar sus pasos.

He utilizado credenciales temporales con OIDC. He comprobado que el rol de staging exige la audiencia `sts.amazonaws.com` y este `sub` exacto:

```text
repo:jjimnz11@236198853/thepower-cicd-aws@1518560441:environment:staging
```

Mi CI solo tiene permiso de lectura y no recibe credenciales de despliegue.

## Cómo he detectado el fallo y recuperado la aplicación

He desplegado primero A y después B. En B he añadido un plazo de atención sin contemplar la prioridad baja, para ensayar un fallo que no cubría la batería inicial. El smoke básico pasaba, pero la consulta de prioridad baja devolvía 500.

He relacionado la respuesta con el `request_id` de CloudWatch y he localizado `KeyError: 'baja'`. He revisado peticiones, errores y latencia en el panel. La alarma ha pasado a `ALARM` al detectar respuestas 5xx. No he configurado destinatarios de notificaciones.

He ejecutado el rollback con el digest original de A. He comprobado que la tarea ejecutaba ese mismo artefacto y que la consulta volvía a responder **200**. No he reconstruido A.

| Mi versión | Commit | Digest |
| --- | --- | --- |
| A, recuperada | `c01ba930fbcc5d384c2f1eaf932e2db95bc67db8` | `sha256:b61ee1bd07137a0bd8ebc5bfce056a70c24b11de10bfee5900bf21b307d98b25` |
| B, ensayo del fallo | `38062060c8aa113020fd0adb1eed7ac335a0b3ac` | `sha256:b6402b4e26df501af460db02ec8086af20716f49a36f42ddd73e7a91f09efbff` |

Después he corregido la prioridad baja y añadido un test para las tres prioridades. He comprobado que el test nuevo falla antes del arreglo y que después pasan los 27 tests. He dejado la corrección integrada en `main`; la última imagen ejecutada en staging durante el ensayo fue A, por el rollback.

## Cómo repito las pruebas locales

Utilizo Python 3.12 y uv desde esta carpeta. Invoco los ejecutables por su ruta porque el nombre `CI:CD` contiene dos puntos:

```bash
uv sync --locked
".venv/bin/ruff" check .
".venv/bin/ruff" format --check .
".venv/bin/cfn-lint" infra/*.yaml
".venv/bin/python" -m pytest -q
API_MODE=demo ".venv/bin/python" -m uvicorn app:crear_app --factory --host 127.0.0.1 --port 8000
```

En otra terminal compruebo la aplicación:

```bash
bash scripts/smoke.sh http://127.0.0.1:8000 desarrollo-local
```

He conservado los parches de ensayo en `cambios/`. Para repetir la secuencia completa parto del commit A en una rama de prueba: no vuelvo a aplicar esos parches sobre la versión final, que ya incorpora el arreglo.

## Cómo protegería los datos

Para un despliegue progresivo empezaría enviando un 10 % del tráfico a la versión nueva, observaría errores y latencia y ampliaría el tráfico si el resultado fuera correcto. Si empeorase, recuperaría el digest anterior. Lo presento como plan; en mi ensayo he utilizado el despliegue rolling de ECS, sin un balanceador que reparta tráfico por porcentajes.

Si añadiera una base de datos, primero ampliaría el esquema manteniendo compatibilidad con la versión anterior; después adaptaría la aplicación y solo retiraría los campos antiguos cuando dejara de necesitarlos. Antes de migrar haría una copia y probaría su restauración con datos ficticios en un entorno separado. Un rollback de la imagen no deshace una migración. Mi API no necesita una base de datos.

## Cómo he cerrado el laboratorio

He guardado las evidencias antes de eliminar los recursos. He retirado primero el stack `s18-jesus-staging`, después las revisiones de tareas y las imágenes propias de ECR, y finalmente el stack `s18-jesus-registro`. He verificado ambos estados `DELETE_COMPLETE` y la ausencia del grupo de logs, panel y alarma. El detalle está en `evidencias/retirada-recursos.json`.

He incluido en [OPERACION.md](OPERACION.md) los pasos de preparación, repetición y retirada. No mantengo recursos del ensayo en ejecución.
