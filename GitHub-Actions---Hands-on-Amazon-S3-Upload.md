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
