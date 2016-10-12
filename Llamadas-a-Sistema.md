<table>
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

--
<a name="Ejecucion"><h2>Ejecución de nuevos programas</h2></a>
