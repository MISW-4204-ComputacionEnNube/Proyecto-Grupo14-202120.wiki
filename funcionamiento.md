Instalación de la API.
1. Descargar el repositorio, url: https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120
2. Ir a la carpeta, comando cd Proyecto-Grupo14-202120/Backend
3. Crear ambiente virtual, comando: python3 -m venv venv
4. Activar ambiente virtual, comando: source venv/bin/activate
5. Instalar requerimientos, comando: pip install -r requirements.txt
6. La API la puede ejecutar con los comandos: flask run -h 0.0.0.0 ó python3 app.py
7. Cancelar la ejecución de la API, combinación de teclas Ctrl+c.
8. Desactivar ambiente virtual, comando: deactivate.

Configuración de Gunicorn y Nginx.
1. Actualice Ubuntu (recomendado 20.04), comando: sudo apt update.
2. Instalar librerias, comando: sudo apt install python3-pip python3-dev build-essential libssl-dev libffi-dev python3-setuptools.
3. Instalar servidor proxy nginx, comando: sudo apt install nginx.
4. Verificar funcionamiento de nginx, comando: sudo sudo systemctl status nginx.service.
5. crear servicio para el servidor de aplicaciones gunicorn, el nombre del servicio "apig14", comando: sudo nano /etc/systemd/system/apig14.service.
6. Contenido del archivo apig14.service:
----------------------------------------------
[Unit]
Description=Gunicorn instance to serve Gunicorn apig14
After=network.target

[Service]
User=user
Group=www-data
WorkingDirectory=/home/user/Proyecto-Grupo14-202120/Backend
Environment="PATH=/home/user/Proyecto-Grupo14-202120/Backend/venv/bin"
ExecStart=/home/user/Proyecto-Grupo14-202120/Backend/venv/bin/gunicorn --workers 4 --bind>

[Install]
WantedBy=multi-user.target
-----------------------------------------------
Nota: lineas delimitan el contenido del archivo.
7. Las rutas son absolutas, cambie user por su usuario.
8. Agregue su usuario al grupo www-data, comando: sudo usermod user -a -G www-data.
9. Inicie el servicio, comando: sudo systemctl start apig14.
10. Habilite el servicio, comando: sudo systemctl enable apig14.
11. Verifique el estado del servicio, comando: sudo systemctl status apig14.
![Gunicorn](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/images/gunicorn.png)
12. Configure el servicios en nginx, comando: sudo nano /etc/nginx/sites-available/apig14.
13. Contenido del archivo apig14 para nginx.
----------------------------------------------
server {
    listen 8080;
    server_name 192.168.1.10;

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/user/Proyecto-Grupo14-202120/Backend/apig14.sock;
    }
}
----------------------------------------------
Nota: lineas delimitan el contenido del archivo.
14. Se esta configurando el puerto 8080 y en server_name, se coloca el dominio, en este caso la ip de la máquina local.
15. Elazar el registro a los sitios habilitados, comando: sudo ln -s /etc/nginx/sites-available/apig14 /etc/nginx/sites-enabled.
16. Prueba de funcionamiento de nginx, comando: sudo nginx -t.
17. Reiniciar nginx, comando: sudo systemctl restart nginx.
18. Verificar funcionamiento de nginx, comando: sudo systemctl status nginx.service.
![Nginx](https://github.com/MISW-4204-ComputacionEnNube/Proyecto-Grupo14-202120/blob/master/images/nginx.png)
19. Borrar regla del firewall, comando: sudo ufw delete allow 5000.
20. Habilitar Nginx en el firewall, comando: sudo ufw allow 'Nginx Full'.

