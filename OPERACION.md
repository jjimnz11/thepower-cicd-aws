# Cómo opero mi laboratorio

## Preparación

Para repetir el ensayo utilizo Python 3.12, uv, Docker, GitHub CLI y AWS CLI. Trabajo desde `entrega`, con acceso a mi repositorio y una sesión temporal de AWS. Compruebo primero mi cuenta, la región y el coste de los recursos que voy a crear.

```bash
export AWS_PROFILE=sesion17 AWS_REGION=eu-north-1 LAB=s18-jesus
export GH_REPO=jjimnz11/thepower-cicd-aws
aws login --profile "$AWS_PROFILE" --region "$AWS_REGION"
aws sts get-caller-identity
gh auth login
```

Mantengo la protección de `main` y la regla de `staging` que solo admite esa rama. Antes de crear un proveedor OIDC compruebo si ya existe: si es compartido, utilizo `CrearProveedorOidc=no` y no lo elimino al terminar.

```bash
aws iam list-open-id-connect-providers
aws cloudformation deploy --stack-name "$LAB-registro"   --template-file infra/01-registro-y-publicacion.yaml --capabilities CAPABILITY_IAM   --parameter-overrides "Lab=$LAB"   "SubPublicar=repo:jjimnz11@236198853/thepower-cicd-aws@1518560441:ref:refs/heads/main"
```

Leo las salidas del stack y configuro `AWS_REGION`, `ECR_REPOSITORY` y `AWS_ROLE_PUBLICAR` como variables del repositorio. Los identificadores anteriores corresponden a mi repositorio; si lo sustituyo, vuelvo a comprobar sus claims.

## Publicación y staging

Reactivo la publicación solo después de recrear el registro y actualizar sus variables:

```bash
gh workflow enable publicar-main.yml -R "$GH_REPO"
gh workflow enable diagnostico-oidc.yml -R "$GH_REPO"
gh workflow enable desplegar-staging.yml -R "$GH_REPO"
```

Integro una PR con tests correctos. Espero a que `Publicar · main` termine y copio su digest. No reutilizo un digest del ensayo anterior después de borrar ECR: necesito una imagen que exista en el nuevo registro.

Ejecuto el diagnóstico OIDC desde `main` y compruebo su `sub`. Con el digest publicado preparo staging:

```bash
# Asigno estos valores a partir de mi publicación y del diagnóstico.
export IMAGE_URI="493013782374.dkr.ecr.eu-north-1.amazonaws.com/$LAB@sha256:DIGEST_PUBLICADO"
export SUB_STAGING="repo:jjimnz11@236198853/thepower-cicd-aws@1518560441:environment:staging"
export MI_IP="$(curl -4fsS https://checkip.amazonaws.com)"
aws cloudformation deploy --stack-name "$LAB-staging"   --template-file infra/02-staging.yaml --capabilities CAPABILITY_IAM   --parameter-overrides "Lab=$LAB" "ImageUri=$IMAGE_URI"   "SubDesplegar=$SUB_STAGING" "AllowedCidr=$MI_IP/32" ApiMode=demo
```

Leo las salidas de staging y configuro en ese environment `AWS_ROLE_DESPLEGAR`, `ECS_CLUSTER`, `ECS_SERVICE` y `ECS_SECURITY_GROUP`. Lanzo el workflow manual desde `main`, con el digest validado y `motivo=despliegue`. Compruebo su smoke y la versión devuelta.

Para un rollback utilizo el mismo workflow con el digest anterior y `motivo=rollback`. Compruebo `/health` y la petición que fallaba; no me limito al estado del job. En `scripts/consulta-baja.sh` puedo indicar el estado esperado para la consulta de prueba.

## Retirada

Guardo los logs, respuestas, métricas y digests antes de eliminar nada. Detengo los workflows de AWS para impedir que publiquen o desplieguen durante la retirada; mantengo activo `CI`.

```bash
gh workflow disable publicar-main.yml -R "$GH_REPO"
gh workflow disable desplegar-staging.yml -R "$GH_REPO"
gh workflow disable diagnostico-oidc.yml -R "$GH_REPO"
aws cloudformation delete-stack --stack-name "$LAB-staging"
aws cloudformation wait stack-delete-complete --stack-name "$LAB-staging"
```

Reviso las revisiones de la familia `s18-jesus`, doy de baja las activas que haya creado y elimino esas revisiones. Después vacío exclusivamente mi repositorio ECR y retiro el stack de registro. No borro recursos ajenos ni un proveedor OIDC compartido.

```bash
aws ecr list-images --repository-name "$LAB"
# Elimino con batch-delete-image los identificadores de mi repositorio.
aws cloudformation delete-stack --stack-name "$LAB-registro"
aws cloudformation wait stack-delete-complete --stack-name "$LAB-registro"
```

Compruebo que no quedan tareas, imágenes, logs, alarmas o paneles del ensayo. Conservo los workflows en el repositorio para poder repetirlo, pero no los reactivo hasta volver a preparar sus recursos y variables.
