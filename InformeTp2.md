## Introducción
<p align=justify>El trabajo consiste en realizar intérprete de línea de comandos. Este programa, que se ejecuta en modo usuario, funciona en cualquier UNIX que soporte interface de caracteres y su función es aceptar comandos ingresados por entrada estandar (teclado), parsearlos, ejecutar la órden y mostrar el resultado en la salida estandar (pantalla), para luego volver a repetir el proceso.</p>

## Desarrollo
### Parte A
<p align=justify>Los primeros pasos para comenzar a realizar el <b>baash</b> fue comenzar con la impresión del <b>prompt</b>. El <b>prompt</b> que se imprime es de la forma <code>[date]username@hostname:path$</code> donde <code>date</code> es la hora de ejecución del comando que se obtuvo con la funcion <code>tiempo_actual()</code>, <code>username</code> es el nombre del usuario del sistema que se obtuvo con la función <code>whoami()</code>, <code>hostname</code> es el nombre de la pc que se obtuvo con la función <code>hostname()</code>, y <code>path</code> es el directorio actual donde se esta trabajando, que se obtiene con la función <code>directorio()</code>.</p>  

>**prompt**  
>![](https://s16.postimg.org/hlrlim3xx/prompt.jpg)   

<p align=justify>A continuación, se creó un bucle infinito, donde se imprimía el prompt y se esperaba por comandos.
Luego se procedió con la detección y ejecucción de los comandos <code>built-in</code>. Los comandos built-in requeridos, que eran el comando <code>exit</code>, que detiene la ejecución del baaash y <code>cd [path]</code> que cambia el directorio de trabajo. Para el cambiar de directorio, se utilizó la llamada a sistema <code>chdir()</code>, y para salir del programa se hizo con un <code>exit()</code>.</p> 

>**exit**  
>![](https://s9.postimg.org/h0c55khxb/exit.jpg)   

>**cd**  
>![](https://s21.postimg.org/8zlcgcfo7/image.jpg)   

<p align=justify>Como siguiente paso, se creó una función <code>read_input(char* argv[], char* cadena)</code> que dado un comando, lo parsea y guarda sus argumentos que posteriormente serán utilizados para la ejecución. Para parsear los argumentos, se dividió el comando ingresado en espacios, y se guardo cada uno de estos argumentos en la variable <code>argv[]</code> y la cantidad de argumentos presentes en un valor retornado por la función.</p>

<p align=justify>Una vez realizado el parseo de argumentos, necesitamos ejecutuar los comandos.
Los comandos pueden ser rutas <b>absolutas</b>, <b>relativas</b>, o rutas que necesitemos encontrar en la variable de entorno <code>PATH</code>. Si el comando que se encuentra en <code>argv[0]</code> es una ruta absoluta, no necesitamos hacer nada. Si, en cambio, es una ruta relativa, la convertimos en una ruta absoluta. Si no se especificó ninguna ruta, debemos ver si podemos encontrar el comando en una de las rutas contenidas en la variable PATH. Para ello, obtenemos el contenido de dicha variable con la función <code>get_path_entries(char* path[])</code>, donde se parsea la cadena de caracteres que nos devolvió función <code>getenv("PATH")</code>, dividiendola en <code>:</code> y guardando cada ruta en <code>path[]</code> y la cantidad de rutas es un valor retornado por dicha función. Luego concatenamos cada ruta con el comando y comprobando si se puede acceder al archivo en esa ruta.
Todo esto se lleva a cabo en la función <code>search_File_Dir(char* arch, char* paths[], char *execvPath)</code>, donde <code>arch</code> es nuestro <code>argv[0]</code>, <code>path[]</code> es un arreglo con las direcciones presentes en la variable de entorno PATH y <code>execvPath</code> es la dirección construida para poder cargar y ejecutar el programa.</p>  

<p align=justify>Una vez que conseguimos la ruta, solo queda ejecutar el comando. Para ello utilizamos uso de las funciones <code>fork()</code> y <code>execv()</code>. Utilizamos fork para crear una copia del proceso, luego desde el proceso hijo, utilizando la función execv para reemplazar la imagen del programa por la del programa que se quería ejecutar desde la línea de comandos. Como parámetros de execv, necesitamos la ruta del ejecutable, que se encontraba en <code>execvPath</code>, y el vector de parámetros que es <code>argV</code>. Luego desde el padre, esperamos que se termine la ejecución del hijo, y volvemos a imprimir el prompt para esperar otro comando.</p>

<p align=justify>Con esto, ya podemos ejecutar cualquier tipo de comandos, sin importar la cantidad de argumentos, ni el tipo de ruta que se le pasa a la linea de comandos. Por ejemplo, podemos ejecutar tanto <code>date</code> como <code>/bin/date</code> como así tambien parados en el home del usuario, hacer <code>../../bin/date</code> y todas producen el mismo resultado.</p>

>**date**  
>![](https://s13.postimg.org/ksmx6t813/date.jpg)

--

### Parte B