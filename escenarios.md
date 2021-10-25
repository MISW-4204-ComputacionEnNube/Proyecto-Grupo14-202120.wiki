## Generalidades.

Las pruebas de estrés se realizan desde otro equipo diferente al utilizado para ejecutar el servidor web y el servidor de base de datos. <br>

## Escenario 1.

Probar la máxima cantidad de requests HTTP por minuto que soporta la aplicación web con usuarios registrados, son pruebas de estrés utilizando la herramienta JMeter en un entorno local. <br>

El escenario y los resultados de las pruebas de estrés son documentados con gráficas que ilustran el comportamiento el sistema a medida que el número de clientes accediendo en la aplicación y se incrementa hasta llegar al punto de degradar completamente el rendimiento de esta. <br>

### Restricciones del escenario.

En las pruebas de estrés el tiempo de respuesta promedio de la aplicación debe ser de máximo 1.500 ms, si este tiempo no se cumple, se concluye que el sistema NO soporta la cantidad de requests de la prueba. En caso de que durante una prueba se generen más de un 1% de errores en los requests de la prueba, se concluye que la aplicación NO soporta la cantidad de requests de la prueba.


## Escenario 2.

Probar cuál es la máxima cantidad de archivos que pueden ser procesados por minuto en la aplicación local. <br>

El escenario y los resultados de las pruebas de estrés deberán ser documentados con gráficas que ilustran cómo se comporta la aplicación a medida que el número de usuarios procesando archivos se incrementa, hasta llegar al punto en que el tiempo para iniciar el procesamiento de un archivo enviado por un usuario supere los 10 minutos (600 segundos). <br>

### Restricciones del escenario.

El archivo enviado a convertir durante las pruebas debe ser de un tamaño superior a las 15 MiB. <br>