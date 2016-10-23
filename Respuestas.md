<a name="A"></a>
###Operación Básica

1. ¿Cómo ejecutamos un archivo que se llama exactamente como un builtin?
<p align=justify>Por ejemplo <code>cd</code> es un builtin, o sea, un comando que forma parte del shell (no existe como un programa independiente del shell). Si quisiéramos ejecutar un programa también llamado <code>cd</code>, deberíamos especificar su ruta absoluta o relativa (por ejemplo deberíamos ingresar <code>./cd</code>, si <code>cd</code> se encontrara en el directorio actual). De esa manera se distingue del comando interno.</p>

2. ¿Por qué las recomendaciones de seguridad indican que es peligroso tener ./ en PATH al más puro estilo DOS?
<p align=justify>Porque da acceso directo al directorio raíz, desde donde se puede acceder a cualquier otro directorio aunque los permisos de usuario estén limitados.</p>

3. Supongamos que existen 2 comandos posibles dentro de la secuencia que contiene PATH, donde el primero en la secuencia no está marcado como ejecutable y el segundo si. ¿Qué hace el intérprete bash, ejecuta el segundo o informa que el primero no tiene permiso de ejecución? (incorporen esta semántica a baash)
<p align=justify>En este caso el bash informa que la primera orden (comando) no se encuentra (no tiene permiso de ejecución) y por ende no muestra nada del primero, y luego muestra el segundo.</p> 

4. Indique qué sucede cuando se tiene un directorio en el pwd actual con el mismo nombre que un archivo ejecutable en el PATH. ¿Dice que no puede ejecutar un directorio o ejecuta el comando que encontró? (sigan esta forma en baash)
<p align=justify>Ejecuta el comando que encontró en PATH porque no es necesario especificarle ruta (si adrede se desea “ejecutar un directorio”, se le debe ingresar la ruta relativa tipo ./ para que el shell devuelva error).</p>

5. Obtengan la lógica más sencilla que unifique los tres tipos de búsqueda.

6. ¿Podemos poner directorios relativos en PATH? (hagan lo propio con baash)
<p align=justify>Sí se pueden poner directorios relativos en PATH aunque no es conveniente, ya que la idea de esta variable de entorno es poder acceder directamente a los programas más importantes, independientemente del directorio actual en el que el shell se encuentre posicionado.</p>

--

<a name="B"></a>
###Procesos en Segundo Plano

1. Investiguen cuales son los comandos internos para manejo de procesos en background de bash.
<p align=justify>Algunos de los comando para el manejo de los procesos en background son &. 
Por ejemplo: <code>$ sleep 5 &</code>. 
Luego de ejecutar el comando sleep, el intérprete devuelve inmediatamente su indicador de listo ($), podemos ejecutar otros sin que haya finalizado el sleep. Otros comandos son: fg (lleva el proceso a foreground) y bg (lleva el proceso a background).</p> 

2. En el ejemplo de arriba el operador '&' funciona como operador de composición paralela. Hay un operador de composición secuencial en Bourne shell. ¿Cuál es?
<p align=justify><code>&&</code> permite hacer composición secuencial de comandos hasta que alguno falle, a partir del cual los subsiguientes comandos no se ejecutan.   
<code>||</code> permite hacer composición secuencial de comandos hasta que alguno no falle.</p>

3. Investiguen como bash forma el árbol de procesos cuando ejecutamos `cmd1 & cmd2 & cmd3 & ... & cmdN`. Piensen la respuesta y luego utilicen pstree para corroborarla. Apliquen los resultados de su observación a baash.


4. Indique cuantas letras 'a' debería imprimir el siguiente programa:
```C
fork();
fork();
fork();
printf("a");
```

Del primer fork salen 2 “a” ya que se crea una copia.    
Del segundo fork salen 2 mas “a” uno del original y otro por la copia que crea el primer fork.   
Del tercero se imprimen 2 por cada uno, o sea 4 veces.    
En total se imprimen 8 “a”. 

--

<a name="C"></a>
###Redirección de la Entrada/Salida

1. Las corrientes estandar stdout y stderr están dirigidas ambas a la consola. ¿Cómo podemos utilizar los opeardores de redirección para separarlas?

2. De más ejemplos de como usar la redireccion de entrada? Tenga cuidado que muchos programas deshabilitan la posibilidad de redirigir la entrada estandar a otra cosa que no sea una terminal.

--

<a name="D"></a>
###Tuberías (pipes)

1. Los pipes existen en el filesystem mientras dura el comando. ¿Dónde se encuentran y que
atributos tiene?

---