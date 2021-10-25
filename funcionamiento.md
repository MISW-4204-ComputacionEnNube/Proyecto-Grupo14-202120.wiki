## API para la aplicación Vymils.
1. La API se puede utilizar en cualquier aplicación o manejador de APIs, se sugiere la utilización de postman. <br>
2. La API se encuentra instalada y configurada en una máquina virtual que suministró el centro de cómputo de la universidad. <br>
3. Para ingresar a la máquina virtual se requiere de la configuración del proxy, sí lo hace con postman va a necesitar ir a configuración, proxy y utilizar como proxy server ```connect2.virtual.uniandes.edu.co``` y el puerto ```443```, como se puede ver en la imagen. <br>
![Proxy](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/images/proxy.png)<br>
4. Los comando y consultas se pueden ejecutar a través de la siguiente dirección ```http://172.23.66.93:8080```, teniendo en cuenta la tarea que se quiere realizar.<br>
<br>

## Comandos y Consultas desde la API.
1. Creación de un usuario POST ```/api/auth/signup```.
2. Ingreso de usuario POST ```/api/auth/login```.
3. Ver todas las tareas GET ```/api/tasks```.
4. Crear una tarea tareas POST ```/api/tasks```.
5. Ver una tarea específica GET ```/api/tasks/<int:id_task>```.
6. Actualizar una tarea específica PUT ```/api/tasks/<int:id_task>```.
7. Eliminar una tarea específica DELETE ```/api/tasks/<int:id_task>```.
8. Descargar un archivo GET ```/api/files/<filename>```.
9. Para mayor información revise la [documentación](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/Docs_Postman/API%20-%20Proyecto-Grupo14-202120.postman_collection.json) de la API en Postman.