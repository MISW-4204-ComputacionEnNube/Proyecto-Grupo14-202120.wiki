##  Configurar servicio Web en Heroku.

1. Crear el archivo de configuración que recibe Heroku para la creación de la instancia Web, utilizando en archivo boot.sh. <br>
2. Se entrega action en github [aquí](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/.github/workflows/main.yml).

## Configurar servicio worker.

1. Crear el archivo de configuración que recibe Heroku para la creación de la instancia Worker, utilizando en archivo covert.sh. <br>

##  Crear servicio AutoScaling en instancia Elastic Compute Cloud (EC2) Servicio Web.

##  CUtilizar el servicio de cola de mensajes (SQS) de AWS.

1. Configurar el servicio de colas para que se comunique entre Heroku y AWS. <br>

## Mantener el Servicio Relational Database Service (RDS) con Base Datos PostgreSQL.

1. Configurar la url que permita la comunicación entre los servicios en Heroku y AWS. <br>

## Mantener el servicio SES ```Simple Email Service```. de AWS.

1. Configurar el servicio de correo sea utilizado por el worker desde Heroku para enviar los mensajes de correo a los usarios.<br>

## Mantener el servicio Bucket S3 ```Simple Cloud Storage (S3)``` en AWS.

1. Configurar el servicio para que permita a los servicios web y worker desde Heroku tener acceso a los archivos originales y convertidos.