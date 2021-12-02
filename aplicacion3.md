## Acceso a la API de la aplicación Vymils AWS 3.

* La aplicación puede ser accesada desde el gestor de APIs de su preferencia a través de la url: ```http://autoscaling-web-grupo14-1-1961375617.us-east-1.elb.amazonaws.com:8080```. <br>

* La aplicación cuenta con la implementación de autoscaling en el Servicio Web, inicia con una instancia y puede llegar a tres instancias de ser requerido.

* La aplicación cuenta con la implementación de Balanceo de Carga en el Servicio Web, que permite dividir la carga de trabajo entre las diferentes instancias Web.

* La aplicación cuenta con la implementación de autoscaling en el Servicio Worker, inicia con una instancia y puede llegar a tres instancias de ser requerido.

* La aplicación cuenta con una cola de mensajes SQS que permite informar desde las instancias Web la creación de una nueva tarea a las instancias Worker.

* Utiliza Relational Database Service (RDS) para la gestión de la base de datos PostgreSQL.

* Los archivos son guradados y despachados desde el servicio Simple Cloud Storage (S3), servicio al cual solo puede acceder las máquinas Web y Worker mediante credenciales.

* La aplicación utiliza el servicio de correo electrónico Simple Email Service (SES) para notificar a los usuarios una vez el archivo a sido convertido.

* Puede acceder a la colección de la documentación de la API realizada en Postman, descargandola haciendo clic [Aquí](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/Docs_Postman/AWS-API-Proyecto-Grupo14-202120.postman_collection.json).
