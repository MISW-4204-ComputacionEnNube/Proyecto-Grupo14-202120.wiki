##  Terminar la instancia Elastic Compute Cloud (EC2) del Servicio Web.

1. Parar y terminar la instancia EC2 que se tenía habilitada en la entrega anterior para el Servicio Web.

## Crear la plantilla de instanciación de las máquinas virtuales Web.

1. Acceder al servicio EC2.
2. Buscar en el menú izquierdo en la parte superior la etiqueta Instancias. Allí seleccionar la opción Plantillas de lanzamiento.
3. Seleccionar el botón Crear Plantilla de Lanzamiento.
4. En la ventana de formulario llenar la información solicitada.
5. Importante, en la parte final del formulario, en los detalles avanzados, se solicita 'datos de usuario' en donde se debe incluir el script bash de ajuste del funcionamiento de la máquina virtual, que se encuentra enseguida y se descarga en el repositorio en la carpeta scripts [aquí](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/Backend/scripts/boot.sh)

##  Crear servicio AutoScaling en instancia Elastic Compute Cloud (EC2) Servicio Web.

1. Acceder al servicio EC2.
2. Buscar en el menú izquierdo en la parte inferior la etiqueta Auto Scaling. Allí seleccionar la opción Grupos de auto scaling.
3. Elegir la plantilla de lanzamiento que se elaboró en la sección anterior.
4. Elegir las opciones de lanzamiento de instancias
5. Configurar las opciones avanzadas
6. Configurar políticas de escalado y tamaño de grupo
7. Añadir notificación
8. Añadir etiqueta
9. Revisar y aprobar.

## Crea el servicio de balanceo de carga en instancia Elastic Compute Cloud (EC2) Servicio Web.

1. Acceder al servicio EC2.
2. Buscar en el menú izquierdo en la parte inferior la etiqueta Load Balancing. Allí seleccionar la opción Load Balancers.
3. Seleccionar el botón Crear Balanceador de Carga.
4. Dentro de las opciones desplegadas seleccione Balanceador de carga de aplicaciones.
5. Complete el formulario con la información solicitada.

## Crear la plantilla de instanciación de las máquinas virtuales Worker.

1. Acceder al servicio EC2.
2. Buscar en el menú izquierdo en la parte superior la etiqueta Instancias. Allí seleccionar la opción Plantillas de lanzamiento.
3. Seleccionar el botón Crear Plantilla de Lanzamiento.
4. En la ventana de formulario llenar la información solicitada.
5. Importante, en la parte final del formulario, en los detalles avanzados, se solicita 'datos de usuario' en donde se debe incluir el script bash de ajuste del funcionamiento de la máquina virtual, que se encuentra enseguida y se descarga en el repositorio en la carpeta scripts [aquí](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/Backend/scripts/boot_worker.sh)

##  Crear servicio AutoScaling en instancia Elastic Compute Cloud (EC2) Servicio Worker.

1. Acceder al servicio EC2.
2. Buscar en el menú izquierdo en la parte inferior la etiqueta Auto Scaling. Allí seleccionar la opción Grupos de auto scaling.
3. Elegir la plantilla de lanzamiento que se elaboró en la sección anterior.
4. Elegir las opciones de lanzamiento de instancias
5. Configurar las opciones avanzadas
6. Configurar políticas de escalado y tamaño de grupo
7. Añadir notificación
8. Añadir etiqueta
9. Revisar y aprobar.

##  Crear servicio de cola de mensajes (SQS).

1. Acceder al servicio SQS.
2. Buscar en la pantalla desplegada el botón Crear una cola.
3. Elegir como tipo de cola FIFO.
4. Asignarle un nombre a la cola.
5. Dejar el resto de parámetros como están por defecto
9. Oprimir el botón de crear cola.

## Mantener el Servicio Relational Database Service (RDS) con Base Datos PostgreSQL.

1. Continuar con el motor de Base de Datos PostgreSQL y la base de datos vynils. <br>
2. Conservar el usuario nube, creado con el comando: ```CREATE ROLE nube WITH CREATEDB LOGIN PASSWORD 'Grupo14';```. <br>
3. El usuario nube, tiene permisos sobre la base de datos vynils, el comando utilizado fue: ```ALTER DATABASE vynils OWNER nube;```. <br>

## Se mantiene el servicio SES ```Simple Email Service```.

1. La configuración del servicio se puede ver en la entrega [anterior](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/wiki/migracion#configurar-simple-email-service-ses).

## Se mantiene el servicio Bucket S3 ```Simple Cloud Storage (S3)```.

1. La configuración del servicio se puede ver en la entrega [anterior](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/wiki/migracion#configurar-simple-email-service-ses).
