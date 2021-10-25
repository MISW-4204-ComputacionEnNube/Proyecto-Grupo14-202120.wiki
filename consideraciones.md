## CONSIDERACIONES ACERCA DE LA APLICACIÓN.

* La aplicación se entrega funcionando en la máquina virtual que suministró el Departamento de Sistemas de la Universidad de los Andes para el ejercicio. <br>

* La máquina se puede acceder configurando un servidor proxy ```connect.virtual.uniandes.edu.co:443``` ó ```connect2.virtual.uniandes.edu.co:443```, en este caso se utilizó la máquina Cloud-64 cuya IP es la 172.23.66.93 y los sevicios se instalaron y habilitaron a través del puerto 8080. <br>

* La máquina virtual cuenta con dos (2) vCPUs, dos (2) GiB en memoria RAM, Sistema Operativo Ubuntu Focal versión 20.04.3 LTS, para el ejercicio se instaló el servidor proxy y atendiendo las restricciones en los puertos, se configuró como puerto el 8080, utilizando para ello Nginx versión 1.18.0 para ubuntu y como servidor de aplicaciones se utilizó Gunicorn según la sugerencia de los tutores y guías, se instaló y configuró Gunicorn versión 20.1.0 y se creo un servicio denominado apig14 persistente en el sistema operativo Linux.<br>

* La aplicación requiere del código almacenado en el presente repositorio y la configuración presentada para su [instalación](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/wiki/instalacion). <br>

* Para su funcionamiento puede consultar la documentación realizada a través de [Postman](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/Docs_Postman/API%20-%20Proyecto-Grupo14-202120.postman_collection.json) y que puede descargar desde el presente repositorio. <br>

* Realizadas las pruebas de estrés por carga y desempeño, se puede concluir que la máquina virtual suministrada con las características presentadas no alcanza para dar cumplimiento a los criterios de aceptación establecidos. <br>

* Según lo evidenciado en publicación realizada en la [página web](https://hackersandslackers.com/deploy-flask-uwsgi-nginx), sitio de [Todd Birchard](https://hackersandslackers.com/author/todd/) es mejor utilizar como servidor de aplicaciones Web Server Gateway Interface "uWSGI", ello se puede consultar en su artículo de donde fue extraida la siguiente imágen: <br>

![uWSGI](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/images/uWSGI.png) <br>

* Creemos que para dar cumplimiento a los criterios de aceptación se requiere una máquina cuando menos tres veces más potente que la suministrada para el ejercicio, es decir, unos 6GB de memoria RAM y seis (6) vCPUs, también se recomienda mejorar el almacenamiento, teniendo en cuenta que no se ha estipulado una política de conservación de la información ni de borrado de la misma. <br>

* También es importante tener en cuenta la cantidad de tareas que se encuentra ejecutando nuestro Gunicorn, que para nuestro caso fueron cuatro (4) las cuales están asociadas al sock que utiliza Nginx. <br>

* Es importante limpiar las instancias o configuraciones que tiene Nginx y que nos e van utilizar, lo mejor es quitarlas y dejar solamente la configuración que estamos empleando.