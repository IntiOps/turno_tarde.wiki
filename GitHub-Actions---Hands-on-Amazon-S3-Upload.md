# Como crear un github action para la subida automatica a S3

Primero en AWS (IAM) debemos tener un usuario con los permisos necesarios para acceder a S3
<br>![S3BucketUser](https://github.com/IntiOps/turno_tarde/assets/9962315/21813ef1-a9e4-46b9-8ae7-0a2c4bd79dcb)

Podemos 
* crear un grupo, dar los permisos al grupo y asociarlo al usuario
* asociar directamente los permisos al usuario

Por temas de rapidez asociaremos directamente todos los permisos de S3 al usuario
<br>![S3UserPermissions](https://github.com/IntiOps/turno_tarde/assets/9962315/5a7075b7-31e9-4597-93c1-eafc8abdc9fe)

Ademas necesitamos que posea un access key y un secret access key
<br>![S3AccessKey](https://github.com/IntiOps/turno_tarde/assets/9962315/8c02922f-b16f-41fc-b621-2a61f8378d91)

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
    Algunas notas:
    * Vemos que la accion se realiza en cada PUSH a la rama MAIN. En nuestro caso puntual, el repositorio posee una rama llamada MAIN, no MASTER como podria suceder en otros repositorios.
    * Vemos que el nombre del trabajo a realizar es "DEPLOY", los STEPS son los pasos a realizar (cada paso tiene un guion '-' al inicio)
    * USES hace un llamado a otra action, en este caso utiliza una action para obtener el commit (actions/checkout@master) y otra action (jakejarvis/s3-sync-action@master) que posee algunos argumentos y variables de entorno
    * En args hemos agregado `--exclude '.git*/*'` para evitar que cualquier folder u archivo que empiece con .git se sincronice a S3. Esto puede ser util si queremos que algunos archivos no sean subidos a S3. `--delete` elimina todo lo que habia anteriormente en el bucket s3
    * Este tipo de variables `${{ secrets.AWS_S3_BUCKET }}` las obtenemos de los secrets de nuestro repositorio
<br>![IntiopsSecrets](https://github.com/IntiOps/turno_tarde/assets/9962315/81d9fdb1-07a6-4861-9785-de3e82cc72c1)

* **Paso3:** Con esto listo podemos probar nuestra nueva action. Para eso hemos creado un archivo `index.html`
<br>![index_html](https://github.com/IntiOps/turno_tarde/assets/9962315/f24d68b2-6e2c-41ea-aa60-3676a9ccbf6e)

    Luego realizamos los clasicos comandos de git:
    * `git add .`
    * `git commit -m "Initial commit for github actions"`
    * `git push`

    Con esto podemos observar que la accion ya se esta realizando en github
<br>![githubAction](https://github.com/IntiOps/turno_tarde/assets/9962315/34436e16-8010-45be-9275-7fd980f42ef1)

    Pero obtenemos un error
<br>![actionError](https://github.com/IntiOps/turno_tarde/assets/9962315/d5443b78-b5ea-42a6-bb3e-e341e1336303)

    Si lo leemos observamos que dice `The bucket does not allow ACLs`
    
    Este es un tema de la configuracion del bucket S3 en AWS (**NOTA:** Estas configuraciones no son optimas en los temas de seguridad, sin embargo las realizamos de esta manera por motivos didacticos sobre el github action)
    * Habilitamos el ACL en el bucket
<br>![bucketACL](https://github.com/IntiOps/turno_tarde/assets/9962315/35b3ee75-ec05-4595-8543-fc1965c1e8aa)
    * Tambien definimos las politicas del bucket
<br>![bucketPolicy](https://github.com/IntiOps/turno_tarde/assets/9962315/9bcfd382-ccaa-47ac-8a60-66b9e44b50be)
    * Y habilitamos el acceso publico
<br>![bucketPublicAccess](https://github.com/IntiOps/turno_tarde/assets/9962315/34fadfd0-ba3c-402b-bd17-7fbdbcee91fb)

* **Paso 4:** Luego si realizamos nuevamente los comandos de git y realizamos el push observamos que ahora no obtenemos ningun error
<br>![actionOK](https://github.com/IntiOps/turno_tarde/assets/9962315/04cefb71-71a9-4ed6-aee4-838b6ad120b2)
    Ademas observamos que los archivos se subieron correctamente al bucket
<br>![bucketWithFiles](https://github.com/IntiOps/turno_tarde/assets/9962315/818ee3c8-0a41-4604-9183-96fc60494074)

