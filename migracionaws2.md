##  Terminar la instancia Elastic Compute Cloud (EC2) del Servicio Web.

1. Parar y terminar la instancia EC2 que teniamos para el Servicio Web.

##  Crear servicio AutoScaling en instancia Elastic Compute Cloud (EC2) Servicio Web.

1. xx

## Mantener el Servicio Relational Database Service (RDS) con Base Datos PostgreSQL.

1. Continuar con el motor de Base de Datos PostgreSQL y la base de datos vynils. <br>
2. Conservar el usuario nube, creado con el comando: ```CREATE ROLE nube WITH CREATEDB LOGIN PASSWORD 'Grupo14';```. <br>
3. El usuario nube, tiene permisos sobre la base de datos vynils, el comando utilizado fue: ```ALTER DATABASE vynils OWNER nube;```. <br>

## Se mantiene el servicio SES ```Simple Email Service```.

1. La conguración del servicio se puede ver en la entrega [anterior](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/wiki/migracion#configurar-simple-email-service-ses).

## Configurar el servidio de AutoScaling para el ```Web Server``` en Instancia EC2.

1. xx
2. Emplenado el siguiente script:
```aaa```
3. El script es lanzado en cada una de las instacias scaladas al momento de su creación.

## Se mantiene la Configuración del ```Worker``` en Instancia EC2.

1. La configuración del servicio se pude ver en la entrega [anterior](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/wiki/migracion#configurar-worker-en-instancia-ec2).

## Configurar el Bucket S3 ```Simple Cloud Storage (S3)```.

1. xxx
