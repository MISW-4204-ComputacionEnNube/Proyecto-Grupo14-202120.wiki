## Migración de la Aplicación API a AWS.
1. Preparar las instancias en Amazon AWS [Documento de Arquitectura](), una instancia EC2 para el ```Web Server``` con acceso a internet y las otras instancias. <br>
2. Configurar la instancia EC2 para el ```Worker``` sin salida internet y con comunicación SSH con el ```Web Server```. <br>
3. Configurar el servicio ```RDS``` PostgreSQL y crear la base de datos ```vynils``` con comunicación con el ```Web Server```. <br>
4. Configurar el servicio Simple Email Service para el envío de mensajes desde el ```Worker``` informado al usuario el procesamiento del archivo al cual le solicitó la conversión y actualizando el estado del proceso en la base de datos. <br>
5. Realizar los ajustes al código de la aplicación en el repositorio de GitHub, en el archivo credenciales.json, con la dirección de la base de datos y adaptar el script para el envío de mensajes a través de correo ya que esta habilitada para hacer el envío de mensajes por Slack. <br>
6. Descargar el repositorio, url: https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120. en la instancia ```Web Server```. <br>
7. Ir a la carpeta del proyecto, comando: ```cd Proyecto-Grupo14-202120/Backend```. <br>
8. Instalara ambiente virtual, comando: ```sudo apt install python3.8-venv```. <br>
9. Crear ambiente virtual, comando: ```python3 -m venv venv```. <br>
10. Activar ambiente virtual, comando: ```source venv/bin/activate```. <br>
11. Instalar requerimientos, comando: ```pip install -r requirements.txt```. <br>
12. La API la puede ejecutar con los comandos: ```flask run -h 0.0.0.0``` ó ```python3 app.py```. <br>
13. Cancelar la ejecución de la API, combinación de teclas Ctrl+c.<br>
14. Desactivar ambiente virtual, comando: ```deactivate```.<br>

## Configurar el servicios de Gunicorn y Nginx en la instancia ```Web Server```.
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
User=ubuntu
Group=www-data
WorkingDirectory=/home/ubuntu/Proyecto-Grupo14-202120/Backend
Environment="PATH=/home/ubuntu/Proyecto-Grupo14-202120/Backend/venv/bin"
ExecStart=/home/ubuntu/Proyecto-Grupo14-202120/Backend/venv/bin/gunicorn --workers 4 --bind unix:apig14.sock -m 007 wsgi:app

[Install]
WantedBy=multi-user.target
```
7. Las rutas son absolutas, cambie user por su usuario.<br>
8. Agregue su usuario al grupo www-data, comando: ```sudo usermod ubuntu -a -G www-data```.<br>
9. Inicie el servicio, comando: ```sudo systemctl start apig14```.<br>
10. Habilite el servicio, comando: ```sudo systemctl enable apig14```.<br>
11. Verifique el estado del servicio, comando: ```sudo systemctl status apig14```.<br>
![Gunicorn](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/images/gunicorn.png)<br>
12. Configure el servicios en nginx, comando: ```sudo nano /etc/nginx/sites-available/apig14```.<br>
13. Contenido del archivo apig14 para nginx.<br>

```
server {
    listen 8080;
    server_name 172.16.1.251;
    client_max_body_size 100M;

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/ubuntu/Proyecto-Grupo14-202120/Backend/apig14.sock;
    }
}
```
14. Se está configurando el puerto 8080 y en server_name, se coloca el dominio, en este caso la ip de la máquina local.<br>
15. Elazar el registro a los sitios habilitados, comando: ```sudo ln -s /etc/nginx/sites-available/apig14 /etc/nginx/sites-enabled```.<br>
16. Prueba de funcionamiento de nginx, comando: ```sudo nginx -t```.<br>
17. Reiniciar nginx, comando: ```sudo systemctl restart nginx```.<br>
18. Verificar funcionamiento de nginx, comando: ```sudo systemctl status nginx.service```.<br>
![Nginx](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/images/nginx.png)<br>
19. Borrar borrar las configuraciones de sites-enabled y sites-available del servidor Nginx, de la ruta ```/etc/nginx/```.<br>
20. Recargar los servicios, comando: ```sudo systemctl daemon-reload```. <br>
21. Habilitar Nginx en el firewall, comando: ```sudo ufw allow 'Nginx Full'```. <br>

## Servicio RDS con Base Datos PostgreSQL.

1. Crear el servicio RDS para emplear PostgreSQL. <br>
2. Una vez se en el servicio, crear usuario nube, comando: ```CREATE ROLE nube WITH CREATEDB LOGIN PASSWORD 'Grupo14';```. <br>
3. Después crear la base de datos vynils, comando: ```CREATE DATABASE vynils WITH OWNER nube;``` para el usuario nube.

## Configurar Worker.

1. Copiar el script convert.sh descargado en del repositoio. <br>
2. Configurar el servicio CRON de ubuntu server para su ejecución cada 10 minutos.

## Configurar NFS
1. xxx. <br>
2. xxx.

## Configurar SES
1. xxx. <br>
2. xxx.