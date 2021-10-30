## Instalación de la API.
1. Descargar el repositorio, url: https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120. <br>
2. Ir a la carpeta, comando: ```cd Proyecto-Grupo14-202120/Backend```. <br>
3. Instalar ambiente virtual, comando: ```sudo apt install python3.8-venv```. <br>
4. Crear ambiente virtual, comando: ```python3 -m venv venv```. <br>
5. Activar ambiente virtual, comando: ```source venv/bin/activate```. <br>
6. Instalar requerimientos, comando: ```pip install -r requirements.txt```. <br>
7. La API la puede ejecutar con los comandos: ```flask run -h 0.0.0.0``` ó ```python3 app.py```. <br>
9. Cancelar la ejecución de la API, combinación de teclas Ctrl+c.<br>
9. Desactivar ambiente virtual, comando: ```deactivate```.<br>

## Configuración de Gunicorn y Nginx.
1. Actualice Ubuntu (recomendado 20.04), comando: ```sudo apt update```.<br>
2. Instalar librerias, comando: ```sudo apt install python3-pip python3-dev build-essential libssl-dev libffi-dev python3-setuptools```.<br>
3. Instalar servidor proxy nginx, comando: ```sudo apt install nginx```.<br>
4. Verificar funcionamiento de nginx, comando: ```sudo systemctl status nginx.service```.<br>
5. crear servicio para el servidor de aplicaciones gunicorn, el nombre del servicio "apig14", comando: ```sudo nano /etc/systemd/system/apig14.service```, puede utilizar otro editor de texto, en este caso se usa nano.<br>
6. Contenido del archivo apig14.service:<br>
```
[Unit]
Description=Gunicorn instance to serve Gunicorn apig14
After=network.target

[Service]
User=user
Group=www-data
WorkingDirectory=/home/user/Proyecto-Grupo14-202120/Backend
Environment="PATH=/home/user/Proyecto-Grupo14-202120/Backend/venv/bin"
ExecStart=/home/user/Proyecto-Grupo14-202120/Backend/venv/bin/gunicorn --workers 4 --bind unix:apig14.sock -m 007 wsgi:app

[Install]
WantedBy=multi-user.target
```
7. Las rutas son absolutas, cambie user por su usuario.<br>
8. Agregue su usuario al grupo www-data, comando: ```sudo usermod user -a -G www-data```.<br>
9. Inicie el servicio, comando: ```sudo systemctl start apig14```.<br>
10. Habilite el servicio, comando: ```sudo systemctl enable apig14```.<br>
11. Verifique el estado del servicio, comando: ```sudo systemctl status apig14```.<br>
![Gunicorn](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/images/gunicorn.png)<br>
12. Configure el servicios en nginx, comando: ```sudo nano /etc/nginx/sites-available/apig14```.<br>
13. Contenido del archivo apig14 para nginx.<br>

```
server {
    listen 8080;
    server_name 192.168.1.10;
    client_max_body_size 100M;

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/user/Proyecto-Grupo14-202120/Backend/apig14.sock;
    }
}
```
14. Se esta configurando el puerto 8080 y en server_name, se coloca el dominio, en este caso la ip de la máquina local.<br>
15. Elazar el registro a los sitios habilitados, comando: ```sudo ln -s /etc/nginx/sites-available/apig14 /etc/nginx/sites-enabled```.<br>
16. Prueba de funcionamiento de nginx, comando: ```sudo nginx -t```.<br>
17. Reiniciar nginx, comando: ```sudo systemctl restart nginx```.<br>
18. Verificar funcionamiento de nginx, comando: ```sudo systemctl status nginx.service```.<br>
![Nginx](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/images/nginx.png)<br>
19. Borrar regla del firewall, comando: ```sudo ufw delete allow 5000```.<br>
20. Habilitar Nginx en el firewall, comando: ```sudo ufw allow 'Nginx Full'```.

## Base Datos PostgreSQL.

1. La base de datos se instala así, comando: sudo apt install postgresql postgresql-contrib. <br>
2. Una vez se instala podemos ejecutar el siguiente comando: ```sudo -i -u postgres```. <br>
3. Para ingresar a la base de datos ejecutamos: ```psql```. <br>
4. El ingreso se realiza con el usuario postgres, crear usuario nube, comando: ```CREATE ROLE nube WITH CREATEDB LOGIN PASSWORD 'Grupo14';```. <br>
5. Después creamos la base de datos vynils, comando: ```CREATE DATABASE vynils WITH OWNER nube;``` para el usuario nube.
6. Para salir se puede digitar exit o \q.
7. se puede ingresar a la base de datos, comendo: ```\c vynils```.
8. El contenido se puede ver son un ```SELECT * FROM nombre_tabla;```.
9. Las tablas las crea la API una vez empiece a funcionar.
10. Las funcionalidades de la Api las puede ver en el ítem Funcionamiento.