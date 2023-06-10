# Como crear un github action para la subida automatica a S3

Primero en AWS (IAM) debemos tener un usuario con los permisos necesarios para acceder a S3
![S3BucketUser](https://github.com/IntiOps/turno_tarde/assets/9962315/21813ef1-a9e4-46b9-8ae7-0a2c4bd79dcb)

Podemos 
* crear un grupo, dar los permisos al grupo y asociarlo al usuario
* asociar directamente los permisos al usuario

Por temas de rapidez asociaremos directamente todos los permisos de S3 al usuario
![S3UserPermissions](https://github.com/IntiOps/turno_tarde/assets/9962315/5a7075b7-31e9-4597-93c1-eafc8abdc9fe)

Ademas necesitamos que posea un access key y un secret access key
![S3AccessKey](https://github.com/IntiOps/turno_tarde/assets/9962315/8c02922f-b16f-41fc-b621-2a61f8378d91)

Para realizar una sincronizacion con Amazon S3 podemos usar la siguiente documentacion https://github.com/marketplace/actions/s3-sync 

## Pasos a realizar en el editor de codigo
* **Paso 1:** Crear una carpeta `.github/workflows` (notar el '.' antes de github)
* **Paso 2:** Crear un archivo .yaml (nosotros hemos creado `main.yaml`) y nos guiamos de la estructura  que nos da la documentacion anterior
```yaml
name: S3 Upload MuniLima Test

on:
  push:
    branches:
    - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@master
    - uses: jakejarvis/s3-sync-action@master
      with:
        args: --acl public-read --follow-symlinks --delete --exclude '.git*/*'
      env:
        AWS_S3_BUCKET: ${{ secrets.AWS_S3_BUCKET }}
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        AWS_REGION: ${{ secrets.AWS_REGION }}   # optional: defaults to us-east-1
        #SOURCE_DIR: 'public'      # optional: defaults to entire repository
```
* Algunas notas:
    * Vemos que la accion se realiza en cada PUSH a la rama MASTER. En nuestro caso puntual, el repositorio posee una rama llamada MAIN, no MASTER. Es necesario realizar este cambio.
    * Vemos que la accion a realizar es un DEPLOY, los STEPS son los pasos a realizar, y al parecer USES utiliza un repositorio de jakejarvis en la rama master (haremos una investigacion mas profunda sobre estos USES).
    * En args hemos agregado --exclude '.git*/*' para evitar que cualquier folder u archivo que empiece con .git se sincronice a S3. Esto puede ser util si queremos que algunos archivos no sean subidos a S3.
    * Env son variables de entorno que se configuran en github
