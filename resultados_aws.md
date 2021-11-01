# Conclusiones Identificadas con las Pruebas de Estrés Ejecutadas. 

## 1. Pruebas de Estrés 

 

 

## 2. Pruebas de Conversión 
 

Se realizaron dos tipos de pruebas de conversión, ambos con las siguientes condiciones: 

* Archivo de 12 MB de formato MP3. 
* 200 tareas incluidas dentro de la base de datos. 
* Ningún proceso extra corriendo en el servidor Worker. 
 

El primer tipo de prueba consistió en convertir de manera secuencial los archivos, de tal forma que se pudiera identificar cuantos eran posibles convertir en un plazo de 10 minutos. 

El segundo tipo de prueba consistió en convertir de manera paralela los archivos, de tal forma que se pudiera identificar si hay ganancia en esta estrategia respecto del procesamiento secuencial e identificar también, con base en los recursos disponibles en la máquina Worker, la cantidad máxima de procesos paralelos antes del colapso del sistema.  La prueba de conversión no logró superar la barrera de 70 procesos paralelos, debido al colapso del sistema. 

De manera comparativa, la aproximación secuencial es más eficiente en tiempo y escalamiento que la de procesamiento paralelo. Considerando un tiempo máximo de 10 minutos y según las pruebas realizadas, se pueden concluir que bajo las condiciones de ejecución se pueden procesar hasta 110 archivos. 


# Consideraciones para Escalamiento. 

## 1. Mejorar la Capacidad de Carga. 
 

## 2. Conversión de Archivos. 

El escalamiento del proceso de conversión, según las pruebas realizadas, es definido en primera medida por la memoria RAM disponible y luego por la CPU. Es posible que, con una máquina con más de una CPU disponible, la aproximación de ejecución paralela sea la acertada respecto de la ejecución serial. 
