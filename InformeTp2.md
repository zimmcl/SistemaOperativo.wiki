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



