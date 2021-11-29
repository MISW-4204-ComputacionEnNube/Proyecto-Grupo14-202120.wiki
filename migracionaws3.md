##  Mantener instancias Elastic Compute Cloud (EC2) del Servicio Web y Servicio de Scaling.

* El grupo de AutoScaling para el servidor web, que inicia con una instancia y escala a tres. <br>
* El servicio de balanceo de carga en instancia Elastic Compute Cloud (EC2) Servicio Web. <br>

## Mantener el Servicio Relational Database Service (RDS) con Base Datos PostgreSQL.

* Continuar con el motor de Base de Datos PostgreSQL, la base de datos vynils, usuario nube y la misma configuración de la entrega anterior. <br>

## Mantenere el servicio SES ```Simple Email Service```.

* El servicio SES, se manteniene con la misma configuración de la entrega anterior. <br>

## Se mantiene la configurar el Bucket S3 ```Simple Cloud Storage (S3)```.

* Se mantiene el Bucket configurado en la entrega anterior. <br>


## Configurar el servicio ```Worker``` en Instancia EC2 en AutoScaling.

1. Terminar la instancia que hacía EC2 que servia de Worker. <br>
2. Acceder al servicio EC2 y seleccionar y crear la Plantillas de lanzamiento. <br>
3. Incorporar el script que cada una de las instancias del worker requiere para realizar el trabajo de conversión en la sección detalles avanzados, script que realiza la conversión de archivos y que no fue posible instalar al iniciar las instacias ya que no se obtuvo acceso a internet.<br>

##  Crear servicio AutoScaling Elastic Compute Cloud (EC2) Servicio Worker.

1. Acceder al servicio EC2 y crear Grupo de auto scaling. <br>
2. Elegir la plantilla de lanzamiento que se elaboró en el paso anterior. <br>
3. Configurar las opciones de lanzamiento de instancias, políticas de escalado y tamaño de grupo. <br>
4. Añadir notificación, etiquetas, revisar y aprobar. <br>

##  Crear servicio Simple Queue Service (SQS) Servicio de Colas para manejar las tareas del Worker.

1. Acceder al servicio SQS y crear una cola. <br>
2. En el formulario desplegado indicar que se trata una de tipo FIFO y asignar el nombre, el resto de parametros se pueden dejar por defecto.
3. Oprimir en el botón "crear una cola".
4. Luego de crear la cola se tiene que sociar a un servicio de notificación SNS.

##  Crear servicio Simple Notification Service (SNS) Servicio de notificación de mensajes para manejar las tareas del Worker.

1. Acceder al servicio SNS y crear un tema. <br>
2. En el formulario desplegado indicar que se trata una de tipo FIFO y asignar el nombre, el resto de parametros se pueden dejar por defecto.
3. Se debe crear una suscripción que vincule el SNS y el SQS.
