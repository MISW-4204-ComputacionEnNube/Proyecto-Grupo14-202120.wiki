##  Terminar la instancia Elastic Compute Cloud (EC2) del Servicio Web.

1. Parar y terminar la instancia EC2 que se tenía habilitada en la entrega anterior para el Servicio Web.

## Crear la plantilla de instanciación de las máquinas virtuales Web.

1. Acceder al servicio EC2.
2. Buscar en el menú izquierdo en la parte superior la etiqueta Instancias. Allí seleccionar la opción Plantillas de lanzamiento.
3. Seleccionar el botón Crear Plantilla de Lanzamiento.
4. En la ventana de formulario llenar la información solicitada.
5. Importante, en la parte final del formulario, en los detalles avanzados, se solicita 'datos de usuario' en donde se debe incluir el script bash de ajuste del funcionamiento de la máquina virtual, que se encuentra enseguida y se descarga en el repositorio en la carpeta scripts [aquí](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/Backend/scripts/boot.sh):
```
user="ubuntu"<br>
group="www-data"<br>
pro_name="Proyecto-Grupo14-202120"<br>
proyecto="/home/$user/$pro_name"<br>
api="/home/$user/$pro_name/Backend"<br>
url="https://github.com/MISW-4204-ComputacionEnNube/$pro_name.git"<br>
api_service="apig14"<br>
port="8080"<br>
ip=`ip addr | grep "inet " | grep "eth0" | cut -d ' ' -f 6 | cut -d '/' -f 1`<br>
echo "Inicia la configuración instancia web "`date '+%Y%m%d%H%M%S'`<br>
apt update -y<br>
apt install git python3-venv python3-pip python3-dev build-essential -y<br>
apt install libssl-dev libffi-dev python3-setuptools nginx awscli ffmpeg -y<br>
mkdir -p /home/$user/.aws<br>
echo -e "[default]<br>
aws_access_key_id = AKIA2VWXL5JUUTXUH57Q<br>
aws_secret_access_key = mo+WraoZbiNfJePR9EE5wlKfI0vExnr3tdNK5Ln<br>
" > /home/$user/.aws/credentials<br>
mkdir -p /root/.aws<br>
echo -e "[default]<br>
aws_access_key_id = AKIA2VWXL5JUUTXUH57Q<br>
aws_secret_access_key = mo+WraoZbiNfJePR9EE5wlKfI0vExnr3tdNK5Ln<br>
" > /root/.aws/credentials<br>
cd /home/$user<br>
git clone $url<br>
if [ ! -d $proyecto ];<br>
then<br>
 echo "Se presento un error en la descarga del repositorio"<br>
 exit 1<br>
fi<br>
if [ ! -d $Api ];<br>
then<br>
 echo "Se presento un error en la descarga del repositorio"<br>
 exit 2<br>
fi<br>
usermod $user -a -G $group<br>
chown -R $user:$group $proyecto<br>
chmod -R a+rw $proyecto<br>
cd $api<br>
python3 -m venv venv<br>
source venv/bin/activate<br>
pip install -r requirements.txt<br>
echo -e "<br>
[Unit]<br>
Description=Gunicorn instance to serve Gunicorn $api_service<br>
After=network.target<br>
[Service]<br>
User=$user<br>
Group=$group<br>
WorkingDirectory=$api<br>
Environment='PATH=$api/venv/bin'<br>
ExecStart=$api/venv/bin/gunicorn --workers 4 --bind unix:$api_service.sock -m 007 wsgi:app<br>
[Install]<br>
WantedBy=multi-user.target<br>
" > /etc/systemd/system/$api_service.service<br>
rm -f /etc/nginx/sites-enabled/default<br>
echo -e "<br>
server {<br>
   listen $port;<br>
   server_name $ip;<br>
   client_max_body_size 100M;<br>
   location / {<br>
       include proxy_params;<br>
       proxy_pass http://unix:$api/$api_service.sock;<br>
   }<br>
}" > /etc/nginx/sites-enabled/$api_service<br>
systemctl enable apig14<br>
systemctl stop apig14<br>
systemctl start apig14<br>
systemctl stop nginx<br>
systemctl start nginx<br>
echo "Instalación terminada "`date '+%Y%m%d%H%M%S'`<br>
```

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

## Mantener el Servicio Relational Database Service (RDS) con Base Datos PostgreSQL.

1. Continuar con el motor de Base de Datos PostgreSQL y la base de datos vynils. <br>
2. Conservar el usuario nube, creado con el comando: ```CREATE ROLE nube WITH CREATEDB LOGIN PASSWORD 'Grupo14';```. <br>
3. El usuario nube, tiene permisos sobre la base de datos vynils, el comando utilizado fue: ```ALTER DATABASE vynils OWNER nube;```. <br>

## Se mantiene el servicio SES ```Simple Email Service```.

1. La configuración del servicio se puede ver en la entrega [anterior](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/wiki/migracion#configurar-simple-email-service-ses).

## Se mantiene la Configuración del ```Worker``` en Instancia EC2.

1. La configuración del servicio se pude ver en la entrega [anterior](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/wiki/migracion#configurar-worker-en-instancia-ec2).

## Configurar el Bucket S3 ```Simple Cloud Storage (S3)```.

1. Acceder al servicio s2.
2. Buscar en el menú izquierdo la opción Buckets.
3. Seleccionar el botón Crear bucket.
4. Completar el formulario con la información solicitada.

