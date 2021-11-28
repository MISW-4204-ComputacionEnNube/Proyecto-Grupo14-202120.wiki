## Acceso a la API de la aplicación Vymils AWS 3.
* La aplicación puede ser accesada desde el gestor de APIs de su preferencia a través de la url: ```http://grupo-autoscaling-grupo14-1-1647521015.us-east-1.elb.amazonaws.com:8080```. <br>
* Puede acceder a la colección de la documentación de la API realizada en Postman, descargandola haciendo clic [Aquí](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/Docs_Postman/AWS-API-Proyecto-Grupo14-202120.postman_collection.json).
* La aplicación cuenta con la implementación de autoscaling en el Servicio Web, inicia con una instancia y puede llegar a tres instancias de ser requerido y cuenta con xx instancias del worker que porcesan los archivos según la distribución que realiza SQS.
* Utiliza Relational Database Service (RDS) para la gestion de la base de datos PostgreSQL.
* Los archivos son guradados y despachados desde el servicio Simple Cloud Storage (S3), servicio al cual solo puede acceder las máquinas Web y Worker mediante credenciales, trabajo gestionado por el servicio SQS.
* La aplicación utiliza el servicio de correo electrónico Simple Email Service (SES) para notificar a los usuarios una vez el archivo a sido convertido.
* Arquitectura actual. <br> <br>
![AWS3](https://github.com/J3LopezL/Imagenes/blob/main/API-AWS3.png)