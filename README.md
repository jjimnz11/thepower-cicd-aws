# Sesión 18 · Mi pipeline de CI/CD

## Qué he preparado

He preparado una API de incidencias con FastAPI y un pipeline de GitHub Actions. Recibo un texto ficticio en `/clasificar` y devuelvo una categoría, una prioridad y una respuesta. Consulto `/health` para comprobar que la aplicación responde y conocer su versión.

He organizado esta entrega como un proyecto independiente. Mantengo la aplicación, los tests, las dependencias bloqueadas, la imagen Docker y la configuración de AWS. No incluyo un historial Git ni resultados de ejecuciones ajenas.

## Cómo compruebo cada cambio

He configurado `CI` para ejecutarse con cada push, con cada pull request hacia `main` y también a mano. Un commit que solo existe en mi ordenador no ejecuta GitHub Actions: necesito subirlo.

En cada ejecución instalo las dependencias con `uv sync --locked`, compruebo que `requirements.lock` coincide con el lock, reviso el código con Ruff, valido las plantillas con cfn-lint y ejecuto pytest. Después construyo la imagen Docker, arranco un contenedor y compruebo su respuesta con `scripts/smoke.sh`.

Utilizo respuestas simuladas para probar entradas incorrectas, clasificaciones válidas, fallos y tiempos de espera del proveedor. No necesito claves de un modelo ni llamadas de pago para estos tests.

He añadido el check final `CI obligatoria`. Solo lo dejo en verde si las comprobaciones anteriores terminan correctamente; si fallan o se omiten, este check falla. No utilizo `continue-on-error` para ocultar fallos.

## Cómo bloqueo el merge

Sé que un workflow en rojo no bloquea por sí solo el merge. Para completar este requisito necesito activar una regla en **mi propio repositorio de GitHub**, aplicada a `main`:

1. Exijo una pull request antes de integrar cambios.
2. Activo los checks obligatorios y selecciono `CI obligatoria` después de su primera ejecución.
3. Exijo que la rama esté actualizada antes de integrar.
4. Aplico la regla también a administradores y no configuro excepciones para saltármela.
5. Impido los force pushes y el borrado de `main`.

He guardado en `configuracion/proteccion-main.json` la configuración propuesta para la protección clásica de la rama. El archivo no activa ninguna regla por estar en el repositorio. Antes de aplicarlo reviso que no sustituya otras protecciones existentes.

Para demostrar el bloqueo crearé una rama de prueba en mi repositorio, aplicaré `cambios/01-pr-con-fallo.patch` y abriré una pull request hacia mi propia rama `main`. Guardaré la ejecución fallida y el estado de merge bloqueado. Después cerraré la PR de prueba sin integrarla. No abriré una PR contra otro repositorio.

## Cómo ejecuto las pruebas en local

Desde esta carpeta utilizo Python 3.12 y uv:

```bash
uv sync --locked
".venv/bin/ruff" check .
".venv/bin/ruff" format --check .
".venv/bin/cfn-lint" infra/*.yaml
".venv/bin/python" -m pytest -q
```

Para comprobar la aplicación sin consumir una API de pago:

```bash
API_MODE=demo ".venv/bin/python" -m uvicorn app:crear_app --factory --host 127.0.0.1 --port 8000
```

En otra terminal compruebo la versión local:

```bash
bash scripts/smoke.sh http://127.0.0.1:8000 desarrollo-local
```

## Cómo preparo el despliegue

En local uso `API_MODE=demo`. Para el modo real configuro el modelo y su clave fuera del código. No subo archivos `.env` con secretos.

He incluido dos plantillas en `infra/`: una para ECR y el rol de publicación, y otra para staging. Antes de utilizarlas necesito comprobar mi cuenta, región, permisos, recursos y coste previsto.

En GitHub configuro `AWS_REGION`, `ECR_REPOSITORY` y `AWS_ROLE_PUBLICAR`. Para staging configuro también `AWS_ROLE_DESPLEGAR`, `ECS_CLUSTER`, `ECS_SERVICE` y `ECS_SECURITY_GROUP`. Restringiré el environment `staging` a la rama `main` y comprobaré el `sub` real con el workflow de diagnóstico OIDC. En la confianza del rol exigiré ese valor exacto y la audiencia `sts.amazonaws.com`.

Tras integrar en `main`, `publicar-main.yml` repite las comprobaciones. Solo después construye y prueba la imagen que publica en ECR, y registra su digest. La imagen de esta publicación vuelve a pasar el smoke antes de subirse; no doy por hecho que sea el mismo artefacto que se construyó en el job anterior.

Desplegaré mediante `desplegar-staging.yml`, desde `main`, indicando el digest publicado. Reutilizo esa imagen sin reconstruirla y compruebo la salud y una petición funcional. Obtengo credenciales temporales mediante OIDC; el workflow de CI no recibe credenciales de despliegue.

## Cómo observo y recupero la aplicación

Registro identificador de petición, versión, duración y estado. En staging consulto los logs y el panel de CloudWatch para localizar un error y revisar latencia y respuestas 5xx.

Para ensayar la recuperación guardaré el digest de una versión A validada, desplegaré una versión B y provocaré un fallo controlado. Después ejecutaré el mismo workflow con el digest de A y el motivo `rollback`. Comprobaré de nuevo `/health` y la petición que fallaba. Solo consideraré demostrado el rollback cuando tenga esas respuestas y las ejecuciones guardadas.

He incluido los parches de ensayo en `cambios/`. Los aplicaré únicamente en ramas o copias de prueba; no dejo el fallo deliberado incorporado a la aplicación entregada.

## Cómo protegería los datos

Para un despliegue progresivo empezaría enviando un 10 % del tráfico a la versión nueva, observaría errores y latencia y ampliaría el tráfico si el resultado fuera correcto. Si empeorase, recuperaría la versión anterior. Lo planteo como plan; no afirmo haber desplegado un reparto de tráfico.

Si añadiera una base de datos, introduciría cambios compatibles con la versión anterior: primero ampliaría el esquema, después adaptaría la aplicación y solo retiraría los campos antiguos cuando dejara de necesitarlos. Antes de una migración haría una copia y probaría su restauración con datos ficticios en un entorno separado. Un rollback de la imagen no deshace una migración de datos.

## Cómo retiraría mis recursos

Al terminar, detendría las pruebas y eliminaría primero mi stack de staging. Después revisaría y vaciaría exclusivamente mi repositorio ECR y eliminaría mi stack de registro. Comprobaría si quedan logs, secretos o recursos con política de retención y retiraría solo los creados para esta práctica. No borraría un proveedor OIDC compartido. Finalmente revisaría que no queden tareas activas ni recursos facturables propios.

## Estado de mi entrega

He preparado los archivos y la configuración local. Todavía no he ejecutado los tests de esta copia, construido su imagen, publicado cambios ni activado la protección de `main`. Tampoco he realizado un despliegue o rollback en AWS para esta entrega.

No doy por cumplido el criterio de merge bloqueado hasta comprobarlo con una pull request real en mi repositorio. Registro lo que falta en `RESULTADOS.md` y guardaré mis pruebas en `evidencias/`.
