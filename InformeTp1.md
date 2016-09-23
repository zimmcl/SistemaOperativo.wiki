<a href="https://travis-ci.org/zimmcl/SistemaOperativo"><img width="45" src="https://cdn.travis-ci.org/images/travis-mascot-150-3791701416eeee8479e23fe4bb7edf4f.png"></a>

|<h6 align=center>Índice</H6>|
|:--|
|[1. Introducción](#1)|
|[2. Desarrollo](#2)  |
|[3. Conclusión](#3)|
|[4. Errores conocidos](#4) |

<a name="1"></a>
## Introducción
ksamp es una utilidad para sistemas basados en Linux que permite observar aspectos generales del sistema, y algunas estadísticas. Esta información se obtiene mediante accesos al `/proc`.
Se debe buscar la información pedida, parsear los datos necesarios e imprimir por el `stdout` de la terminal de Linux.

<a name="2"></a>
## Desarrollo
ksamp tiene 3 modos de operación: simple (ParteB), estadísticas (ParteC), y cíclico (ParteD).
<h4>MODO SIMPLE:</h4> 
>Se invoca simplemente corriendo "ksamp", sin argumentos: `$ ./ksamp`

En este modo se presenta solo información general: 
 <h4>* Fecha</h4>
`/proc/driver/rtc`   
La fecha se encuentra en la línea `rtc_date` y el hora en `rtc_time`. 
 <h4>* Información del CPU</h4>
`/proc/cpuinfo`   
El archivo `cpuinfo` nos ofrece datos sobre el CPU de nuestra PC, tales como el nombre, el modelo, el tipo, la cantidad de núcleos, la frecuencia a la que trabajo, entre otros. En nuestro caso solo necesitamos el tipo encontrado en la línea `vendor_id` y el modelo encontrado en la línea `model name`. 
 <h4>* Versión de kernel</h4>
`/proc/version`   
El archivo `version` del sistema de archivos `/proc` contiene información, entre otras cosas, sobre el kernel. 
 <h4>* Nombre del equipo</h4>
`/proc/sys/kernel/hostname`
 <h4>* Tiempo que ha estado encendido el sistema</h4>
`/proc/uptime`   
Este archivo contiene dos valores numéricos. El primero es el que necesitamos, contiene el numero de segundos que transcurrió desde el incio del sistema operativo. Para que sea legible, lo transformamos en formato `hh:mm:ss`.
 <h4>* Cantidad de sistemas de archivos soportados por el Kernel</h4>
`/proc/filesystems`   
En este archivo se encuentran listados linea por linea, los diferentes sistemas de archivos soportados por el sistema operativo. Por lo tanto, contando la cantidad de líneas, obtenemos la cantidad.

####Salida por terminal
<p align="center">
<img src="http://s10.postimg.org/4mrmld24p/ksamp.jpg"</p>

--

<h4>MODO ESTADÍSTICAS:</h4>
>Se invoca con el argumento "−s": `$ ./ksamp -s`
 
Este modo presenta toda la información del modo simple, más información sobre:
 <h4>* El uso de CPU por parte de usuario, sistema e idle</h4>
`/proc/stat`   
De este archivo, podemos conseguir los diferentes tiempos del CPU. Necesitamos el tiempo utilizado en procesos del usuario, el tiempo utilizado en procesos del sistema, y el tiempo en reposo. Estos valores se encuentran representados en **USER_HZ** (una centésima de segundo 1/100 segundos). Por lo tanto, necesitaremos realizar una transformación para pasarlo a formato `hh:mm:ss`.
 <h4>* Cantidad de procesos creados desde el inicio</h4>
`/proc/stat`  
En el mismo archivo `stat`, pero en la linea `processes` podemos obtener la cantidad de procesos que han sido creados hasta el momento.
 <h4>* Hora de inicio del sistema</h4>
`/proc/stat`  
En la línea `btime` se presenta el tiempo de inicio del sistema.
 <h4>* Cambios de contexto realizados</h4>
`/proc/stat`  
La línea `ctxt` del archivo `stat` nos ofrece la cantidad de cambios de contexto que hacen sucedido.    
 
####Salida por terminal
<p align="center">
<img src="http://s14.postimg.org/xxhdwhlnl/ksamp_S.jpg"</p>
  
--

<h4>MODO CÍCLICO:</h4>
>Se invoca con el argumento "−l" seguido por dos argumentos numéricos arg1 y arg2:   
 `$ ./ksamp -l arg1 arg2`

En este modo, se muestra la misma información que en el modo estadísticas, y luego cada `arg1` segundos se muestra información sobre:
<h4>* Accesos a discos</h4>
`/proc/diskstats`   
En este archivo se encuentra diferente tipo de información sobre el disco. La que nos interesa se halla en la línea `sda` `campo 1` para lecturas y `campo 5` para escrituras.
<h4>* Memoria</h4>
`/proc/meminfo`   
El archivo `meminfo` nos ofrece información sobre la memoria RAM de nuestra PC. La información que necesitamos es la cantidad de memoria RAM libre, y total. Esto lo podemos encontrar en las lineas `MemFree` y `MemTotal`
<h4>* Carga del sistema</h4>
`/proc/loadavg`   
Aquí obtendremos el promedio de carga por minuto del sistema.

 hasta que hayan trascurrido `arg2` segundos.

####Salida por terminal
<p align="center">
<img src="http://s21.postimg.org/6veb7uvjb/ksamp_L.jpg"</p>

--

Para controlar las opciones ingresadas, se utiliza la funcion `getopt()`, que nos facilita la manera de parsear las opciones y los argumentos con los que se llama al programa.

--

<a name="3"></a>
## Conclusión
Luego de la realización de este trabajo, se comenzó a comprender como funciona un sistema operativo. Los datos que obtuvimos son solo una pequeña parte de toda la información que nos provee el sistema de archivos `/proc`.  
Resulta de gran utilidad el uso de parámetros para listar solo la información que se quiere ver.

---

<a name="4"></a>
###Errores conocidos
El tiempo de uso del CPU se nos presenta en una unidad no temporal. La bibliográfica indica que históricamente para obtener un valor temporal a partir del dato suministrado había que dividirlo por 100 para todas las arquitecturas. No obstante se comenta que algunas arquitecturas soportan otros valores, convirtiendo este dato en un valor variable.
Por tanto y concluyendo a los valores de uso del CPU por parte del usuario y del sistema se los dividido por 100, mientras que al CPU en reposo fue dividido por 1000.   

---