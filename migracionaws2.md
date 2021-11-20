##  Terminar la instancia Elastic Compute Cloud (EC2) del Servicio Web.

1. Parar y terminar la instancia EC2 que teniamos para el Servicio Web.

##  Crear servicio AutoScaling en instancia Elastic Compute Cloud (EC2) Servicio Web.

1. xx

## Mantener el Servicio Relational Database Service (RDS) con Base Datos PostgreSQL.

1. Continuar con el motor de Base de Datos PostgreSQL y la base de datos vynils. <br>
2. Conservar el usuario nube, creado con el comando: ```CREATE ROLE nube WITH CREATEDB LOGIN PASSWORD 'Grupo14';```. <br>
3. El usuario nube, tiene permisos sobre la base de datos vynils, el comando utilizado fue: ```ALTER DATABASE vynils OWNER nube;```. <br>

## Se mantiene el servicio SES ```Simple Email Service```.

1. La conguración del servicio se puede ver en la entrega [anterior](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/wiki/migracion#configurar-simple-email-service-ses).

## Configurar el servidio de AutoScaling para el ```Web Server``` en Instancia EC2.

1. xx
2. Emplenado el siguiente script:
```
#!/usr/bin/bash
# -*- coding: utf-8 -*-
​
# ----------------------------------------------------------------------------
​
# Definición del script para descargar el proyecto e instalar los servicios en el Web Server.
​
# ----------------------------------------------------------------------------
​
# creditos
# __author__ = "José López Lesmes"
# __review__ = "Santiago Salinas Vargas"
# __copyright__ = "Grupo 14"
# __credits__ = ["Grupo 14"]
# __license__ = "GPLv3"
# __version__ = "1.0.0"
# __email__ = "jl.lopez77.edu.co"
# __status__ = "Dev"
# __date__ = "2021-11-10 18:00"
​
# ----------------------------------------------------------------------------
​
# Preparar el sistema para la instalación de los servicios.
​
apt update
apt upgrade
apt install git
git config --global user.name "J3LopezL"
git config --global user.email jl.lopez77@uniandes.edu.co
apt install python3.8-venv
apt install python3-pip python3-dev build-essential libssl-dev libffi-dev python3-setuptools
apt install nginx
usermod "$(whoami)" -a -G www-data
​
function servicioApi(){
  echo "[Unit]" | tee -a /etc/systemd/system/apig14.service
  echo "Description=Gunicorn instance to serve Gunicorn apig14" | tee -a /etc/systemd/system/apig14.service
  echo "After=network.target" | tee -a /etc/systemd/system/apig14.service
  echo -e | tee -a /etc/systemd/system/apig14.service
  echo "[Service]" | tee -a /etc/systemd/system/apig14.service
  echo "User=$(whoami)" | tee -a /etc/systemd/system/apig14.service
  echo "Group=www-data" | tee -a /etc/systemd/system/apig14.service
  echo "WorkingDirectory=/home/"$(whoami)"/Proyecto-Grupo14-202120/Backend" | tee -a /etc/systemd/system/apig14.service
  echo "Environment="PATH=/home/"$(whoami)"/Proyecto-Grupo14-202120/Backend/venv/bin"" | tee -a /etc/systemd/system/apig14.service
  echo "ExecStart=/home/"$(whoami)"/Proyecto-Grupo14-202120/Backend/venv/bin/gunicorn --workers 4 --bind unix:apig14.sock -m 007 wsgi:app" | tee -a /etc/systemd/system/apig14.service
  echo -e | tee -a /etc/systemd/system/apig14.service
  echo "[Install]" | tee -a /etc/systemd/system/apig14.service
  echo "WantedBy=multi-user.target" | tee -a /etc/systemd/system/apig14.service
}
​
function servicioNginx(){
  echo "server {" | tee -a /etc/nginx/sites-available/apig14
  echo "    listen 8080;" | tee -a /etc/nginx/sites-available/apig14
  echo "    server_name 172.16.1.251;" | tee -a /etc/nginx/sites-available/apig14
  echo "    client_max_body_size 100M;" | tee -a /etc/nginx/sites-available/apig14
  echo -e | tee -a /etc/nginx/sites-available/apig14
  echo "    location / {" | tee -a /etc/nginx/sites-available/apig14
  echo "        include proxy_params;" | tee -a /etc/nginx/sites-available/apig14
  echo "        proxy_pass http://unix:/home/"$(whoami)"/Proyecto-Grupo14-202120/Backend/apig14.sock;" | tee -a /etc/nginx/sites-available/apig14
  echo "    }" | tee -a /etc/nginx/sites-available/apig14
  echo "}" | tee -a /etc/nginx/sites-available/apig14
}
​
echo "Inicia configuración instancia web "`date '+%Y%m%d%H%M%S'`
Proyecto="/home/"$(whoami)"/Proyecto-Grupo14-202120"
​
# Verificar la existencia de la carpeta del proyecto.
if [ ! -d $Proyecto ]; then
  cd /home/"$(whoami)"/
  # Descarga del repositorio los archivos requeridos
  git clone -b releasev2 git@github.com:MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120.git
  Api="/home/"$(whoami)"/Proyecto-Grupo14-202120/Backend"
  # Verifica que se haya descargado la carpeta principal del proyecto
  if [ -d $Api ]; then
    cd $Proyecto
    # Borra directorios no requeridos
    rm -rf Docs_Postman
    rm -rf images
    cd $Api
    # rm -rf files
    rm -rf scripts
    # Instalación del ambiente virtual
    python3 -m venv venv
    # Activa el ambiente virtual
    source venv/bin/activate
    # Instala los paquetes requeridos para el proyecto 
    pip install -r requirements.txt
    # Desactiva el ambiente virtual
    deactivate
    # Crear el servicio de Gunicorn con el nombre apig14 en el sistema.
    servicioApi
    # Habilitar el servicio de Nginx por el puerto 8080 sock apig14.
    rm -rf /etc/nginx/sites-available/*
    rm -rf /etc/nginx/sites-enabled/*
    servicioNginx
    # Iniciar los servicios instalados.
    systemctl start apig14
    systemctl enable apig14
    ln -s /etc/nginx/sites-available/apig14 /etc/nginx/sites-enabled
    systemctl restart nginx
    ufw allow 'Nginx Full'
  else
    echo "Se presento un error en la descarga del repositorio"
  fi
echo "Instalación terminada "`date '+%Y%m%d%H%M%S'`
fi
```
3. El script es lanzado en cada una de las instacias scaladas al momento de su creación.

## Se mantiene la Configuración del ```Worker``` en Instancia EC2.

1. La configuración del servicio se pude ver en la entrega [anterior](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/wiki/migracion#configurar-worker-en-instancia-ec2).

## Configurar el Bucket S3 ```Simple Cloud Storage (S3)```.

1. xxx
