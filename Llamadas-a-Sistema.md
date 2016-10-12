<table>
      <tr>
          <td align=center>Indice</td>
      </tr>
      <tr>
          <td><a href="#Creacion">1. Creación de Procesos</a></td>
      </tr>
      <tr>
          <td><a href="#Ejecucion">2. Ejecución de nuevos programas</a></td>
      </tr>
</table>

<a name="Creacion"><h2>Creación de Procesos</h2></a>
<p align="justify">A la hora de crear procesos linux provee de dos funciones para dicho cometido, la función clone() y la función fork(). Ambas crean un nuevo proceso a partir del proceso padre pero de una manera distinta.</p>
<p align="justify">Cuando utilizamos la llamada al sistema <i>fork</i>, el proceso hijo creado es una copia exacta del padre (salvo por el PID y la memoria que ocupa). Al proceso hijo se le facilita una copia de las variables del proceso padre y de los descriptores de fichero. Es importante destacar que las variables del proceso hijo son una copia de las del padre (no se refieren físicamente a la misma variable), por lo que modificar una variable en uno de los procesos no se refleja en el otro.</p>
<p align="justify">La llamada al sistema <i>clone</i> es mucho más genérica y flexible que el fork, ya que nos permite definir qué van a compartir los procesos padre e hijo.</p> 

###<u>fork</u>
`#include <unistd.h>`   
`int fork ()`

<p align="justify">fork crea un nuevo proceso; pero no lo inicia desde un nuevo programa. Los segmentos de datos de usuario y del sistema, y el segmento de instrucciones del nuevo proceso (hijo) son copias casi exactas del proceso que realizó la llamada (padre).</p>   
El valor de retorno de fork es:

|Acción|Retorno|
|:--|:--|
|<i>fork</i> exitoso y nos encontramos en el Proceso hijo|0|
|<i>fork</i> exitoso y nos encontramos en el Proceso padre|PID del proceso hijo|
|<i>fork</i> fracasa y no puede crear un nuevo proceso|-1| 

El proceso hijo hereda la mayoría de los atributos del proceso padre, ya que se copian de su segmento de datos del sistema. Sólo algunos atributos difieren entre ambos:

 * PID
 * archivos: El hijo obtiene una copia de la tabla de descriptores de archivo del proceso padre, con lo que comparten el puntero del archivo. Si uno de los procesos cambia ese puntero (realiza una operación de E/S) la siguiente operación de E/S realizada por el otro proceso se hará a partir de la posición indicada por el puntero modificado por el primer proceso. Sin embargo, al existir dos tablas de descriptores de archivos si un proceso cierra su descriptor, el otro no se ve afectado.

Por lo anterior podemos decir que en el momento de la llamada a <i>fork</i> el proceso hijo:
 * es una copia exacta del padre excepto el PID.
 * tiene las mismas variables y ficheros abiertos.
 * las variables son independientes (padre e hijo tienen distintas memorias).
 * los ficheros son compartidos (heredan el descriptor).

###<u>clone</u>
{_falta texto_}

--
<a name="Ejecucion"><h2>Ejecución de nuevos programas</h2></a>
`#include <unistd.h>`    
`int execl (char *path, char *arg0, char *arg1, . . . ,char *argN, char *null)`    
`int execle (char *path, char *arg0, . . . ,char *argN, char *null, char *envp[])`    
`int execlp (char *file, char *arg0, char *arg1, . . . ,char *argN, char *null)`    
`int execv (char *path, char *argv[])`    
`int execve (char *path, char *argv[], char *envp[])`    
`int execvp (char *file, char *argv[])`   

<p align="justify">La llamada al sistema <i>exec</i> permite remplazar los segmentos de instrucciones y de datos de usuario por otros nuevos a partir de un archivo ejecutable en disco, con lo que se consigue que un proceso deje de ejecutar instrucciones de un programa y comience a ejecutar instrucciones de un nuevo programa. <i>exec</i> no crea ningún proceso nuevo.</p>   
<p align="justify">Como el proceso continua activo su segmento de datos del sistema apenas es perturbado, la mayoría de sus atributos permanecen inalterados. En particular, los descriptores de archivos abiertos permanecen abiertos después de un <i>exec</i>. Esto es importante puesto que algunas funciones de la librería C (como printf) utilizan buffers internos para aumentar el rendimiento de la E/S; si un proceso realiza un <i>exec</i> y no se han volcado (sincronizado) antes los buffers internos, los datos de estos buffers se perderán. Por ello es habitual cerrar los descriptores abiertos antes de realizar una llamada al sistema <i>exec</i>.</p>

Descripción de los argumentos:

|Argumento|Descripción|
|:--|:--|
|path, file|Nombre del nuevo programa a ejecutar con su trayectoria. Ej: "/bin/cp".    <p align=justify>Las versiones de exec que utilizan file en lugar de path utilizan la variable de entorno PATH para localizar el programa a ejecutar, por lo que en esos casos no es necesario especificar la trayectoria al programa si este se encuentra en alguno de los directorios especificados en PATH</p>|
|arg0|<p align=justify>Primer argumento del programa. Por convención suele asignarse el nombre del programa sin la trayectoria. Ejemplo: "cp"</p>|
|arg1 ... argN|Conjunto de parámetros que recibe el programa para su ejecución.|
|argv|<p align=justify>Matriz de punteros a cadenas de caracteres. Estas cadenas de caracteres constituyen la lista de argumentos disponibles para el nuevo programa. El último de los punteros debe ser NULL. Por convención, este array debe contener al menos un elemento (nombre del programa).</p>|
|argp|<p align=justify>Matriz de punteros a cadenas de caracteres. Estas cadenas de caracteres constituyen el entorno de ejecución del nuevo programa.</p>|

Tabla comparativa de las diferentes versiones de exec:

|Versión|Formato de argumentos|Paso del entorno|PATH|
|:--|:--|:--|:--|
|execl|lista|automático|no|
|execv|array|automático|no|
|execle|lista|manual|no|
|execve|array|manual|no|
|execlp|lista|automático|si|
|exevp|array|automático|si|

---