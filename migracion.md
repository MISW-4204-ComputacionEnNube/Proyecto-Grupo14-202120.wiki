## Migración de la Aplicación API a AWS.

1. Preparar las instancias en Amazon AWS. <br>
* Configurar la instancia EC2 para el ```Web Server```. <br>
* Configurar la instancia EC2 para el ```Worker```. <br>
* Configurar la instancia EC2 para el ```NFS```. <br>
2. Configurar el servicio ```RDS``` PostgreSQL y crear la base de datos ```vynils```. <br>
3. Configurar el servicio Simple Email Service para el envío de mensajes desde el ```Worker``` informado al usuario el procesamiento del archivo al cual le solicitó la conversión y actualizando el estado del proceso en la base de datos. <br>
4. Realizar los ajustes al código de la aplicación en el repositorio de GitHub, en el archivo credenciales.json, con la dirección de la base de datos y adaptar el script para el envío de mensajes a través de correo ya que esta habilitada para hacer el envío de mensajes por Slack. <br>
5. Descargar el repositorio, url: https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120. en la instancia ```Web Server```. <br>
6. Ir a la carpeta del proyecto, comando: ```cd Proyecto-Grupo14-202120/Backend```. <br>
7. Instalara ambiente virtual, comando: ```sudo apt install python3.8-venv```. <br>
8. Crear ambiente virtual, comando: ```python3 -m venv venv```. <br>
9. Activar ambiente virtual, comando: ```source venv/bin/activate```. <br>
10. Instalar requerimientos, comando: ```pip install -r requirements.txt```. <br>
11. La API la puede ejecutar con los comandos: ```flask run -h 0.0.0.0``` ó ```python3 app.py```. <br>

## Configurar el servicios de Gunicorn y Nginx en la instancia ```Web Server```.

1. Actualice Ubuntu usando el comando: ```sudo apt update```. <br>
2. Instalar librerias, comando: ```sudo apt install python3-pip python3-dev build-essential libssl-dev libffi-dev python3-setuptools```. <br>
3. Instalar servidor proxy nginx, comando: ```sudo apt install nginx```. <br>
4. Verificar funcionamiento de nginx, comando: ```sudo systemctl status nginx.service```. <br>
5. Crear servicio para el servidor de aplicaciones gunicorn, el nombre del servicio "apig14", comando: ```sudo nano /etc/systemd/system/apig14.service```, puede utilizar otro editor de texto, en este caso se usa nano. <br>
6. Contenido del archivo apig14.service: <br>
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
7. Las rutas deben ser absolutas. <br>
8. Agregue el usuario al grupo www-data, comando: ```sudo usermod ubuntu -a -G www-data```. <br>
9. Inicie el servicio, comando: ```sudo systemctl start apig14```. <br>
10. Habilite el servicio, comando: ```sudo systemctl enable apig14```. <br>
11. Verifique el estado del servicio, comando: ```sudo systemctl status apig14```. <br>
![Gunicorn](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/images/gunicorn.png) <br>
12. Configure el servicios en nginx, comando: ```sudo nano /etc/nginx/sites-available/apig14```. <br>
13. Contenido del archivo apig14 para nginx. <br>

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
14. Se está configurando el puerto 8080 y en server_name, se coloca el dominio, en este caso la ip de la máquina local. <br>
15. Enlazar el registro a los sitios habilitados, comando: ```sudo ln -s /etc/nginx/sites-available/apig14 /etc/nginx/sites-enabled```. <br>
16. Prueba de funcionamiento de nginx, comando: ```sudo nginx -t```. <br>
17. Reiniciar nginx, comando: ```sudo systemctl restart nginx```. <br>
18. Verificar funcionamiento de nginx, comando: ```sudo systemctl status nginx.service```. <br>
![Nginx](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/images/nginx.png) <br>
19. Borrar las configuraciones por default de sites-enabled y sites-available del servidor Nginx, de la ruta ```/etc/nginx/```. <br>
20. Recargar los servicios, comando: ```sudo systemctl daemon-reload```. <br>
21. Habilitar Nginx en el firewall, comando: ```sudo ufw allow 'Nginx Full'```. <br>

## Servicio RDS con Base Datos PostgreSQL.

1. Crear el servicio RDS para emplear PostgreSQL, indicándolo que cree de una vez la base de datos vynils. <br>
2. Una vez esté habilitado el servicio, crear el usuario nube, comando: ```CREATE ROLE nube WITH CREATEDB LOGIN PASSWORD 'Grupo14';```. <br>
3. Después asigne la base de datos vynils al usuario nube, comando: ```ALTER DATABASE vynils OWNER nube;```. <br>

## Configurar Worker.

1. Conectarse a la instancia por SSH. <br>
2. Como usuario root instalar la aplicación de conversión de formato de audio: ```sudo apt-get install ffmpeg```. <br>
3. Descargar el repositorio, url: https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120. en el home del usuario ubuntu. <br>
4. El script de ejecución de conversión reside en: ```/home/ubuntu/Proyecto-Grupo14-202120/Backend/scripts/convert.sh```. <br>
5. Configurar el servicio CRON de ubuntu server para su ejecución cada 10 minutos. <br>

## Configurar NFS
1. Conectarse a la instancia ```NFS``` por SSH. <br>
2. Instale el paquete mediante el comando ```sudo apt-get install nfs-kernel-server```, que le permitirá compartir los directorios en red. <br>
3. Cree el directorio donde residirán los archivos compartidos : ```mkdir -p /var/nfs/general```. <br>
4. Cámbiele los permisos al directorio recién creado: ```chown nobody:nogroup /var/nfs/general```. <br>
5. Incluya el siguiente texto en el archivo /etc/exports: ```/var/nfs/general        172.16.1.0/24(rw,sync,no_root_squash,no_subtree_check)```. Esto le indica al sistema que comparta la carpeta con todos los equipos en la res 172.16.1.0/24 de manera que puedan leerla y escribirla. <br>
6. Una vez que termine de hacer estos cambios, guarde y cierre el archivo. A continuación, para hacer que los intercambios estén disponibles para los clientes que ha configurado, reinicie el servidor NFS con el siguiente comando: ```sudo systemctl restart nfs-kernel-server```. <br>
7. Conéctese por SSH a las otras dos instancias Web y Worker e instale el paquete ```sudo apt-get install nfs-common```, que proporciona funcionalidad NFS sin incluir componentes del servidor. <br>
8. En cada instancia para montar la carpeta compartida remota desde ```NFS``` automáticamente al arranque se debe añadir al archivo /etc/fstab el siguiente texto: ```172.16.1.186:/var/nfs/general /home/ubuntu/Proyecto-Grupo14-202120/Backend/files nfs auto,nofail,noatime,nolock,intr,tcp,actimeo=1800 0 0```. <br>
9. En cada instancia monte la carpeta compartida mediante el comando: ```mount /home/ubuntu/Proyecto-Grupo14-202120/Backend/files```. <br>

## Configurar SES
1. xxx. <br>
2. xxx.