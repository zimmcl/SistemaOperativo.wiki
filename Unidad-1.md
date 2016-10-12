<h2 align=center><u>UNIDAD 1</u></h2>
<p align=justify><i>Un sistema operativo explota los recursos hardware de uno o más procesadores para proporcionar un conjunto de servicios a los usuarios del sistema. El sistema operativo también gestiona la memoria secundaria y los dispositivos de E/S para sus usuarios.</i></p>
---

<h4>1.1 Enumere y defina brevemente los cuatro elementos principales de un computador.</h4>
Los cuatro elementos estructurales principales son:
 * <b>Procesador</b>. Controla el funcionamiento del computador y realiza sus funciones de procesamiento de datos.
 * <b>Memoria principal</b> (memoria real, memoria primaria). Almacena datos y programas. Esta memoria es habitualmente volátil.
 * <b>Módulos de E/S</b>. Transfieren los datos entre el computador y su entorno externo. Entre los elementos del entorno se encuentran los dispositivos de memoria secundaria, equipos de comunicación, terminales, entre otros.
 * <b>Bus del sistema</b>. Proporciona comunicación entre los procesadores, la memoria principal y los módulos de E/S.

<u>Visión de los componentes en alto nivel</u>   
<p align=justify>Una de las funciones del procesador es el intercambio de datos con la memoria. Para este fin, se utilizan normalmente dos registros internos al procesador: un registro de dirección de memoria (RDIM), que especifica la dirección de memoria de la siguiente lectura o escritura; y un registro de datos de memoria (RDAM), que contiene los datos que se van a escribir en la memoria o que recibe los datos leídos de la memoria.</p>
<p align=justify>Un módulo de memoria consta de un conjunto de posiciones definidas mediante direcciones numeradas secuencialmente. Un módulo de E/S transfiere datos desde los dispositivos externos hacia el procesador y la memoria, y viceversa. Contiene buffers que mantienen temporalmente los datos hasta que se pueden enviar.</p>

<p align="center">
<img src="https://s15.postimg.org/ppnzxcb0b/Componentes_Alto_Nivel.png" width="350" height="350"</p>

--

<h4>1.2 Defina las dos categorías principales de los registros del procesador.</h4>

**Registros visibles para el usuario**. Accesibles por medio del lenguaje máquina ejecutado por el procesador. Los tipos de registros que están normalmente disponibles son:
 * Registros de datos.
 * Registros de dirección. Contienen direcciones de memoria principal de datos e instrucciones.

**Registros de control y estado**. Usados por el procesador para controlar su operación y por rutinas privilegiadas del SO para controlar la ejecución de programas.
 * Contador de programa (PC). Contiene la dirección de la próxima instrucción que se leerá de la memoria.
 * Registro de instrucción (IR). Contiene la última instrucción leída.
 * Palabra de estado del programa (PSW). Contiene información de estado.

--

<h4>1.3 En términos generales, ¿cuáles son las cuatro acciones distintas que puede especificar una instrucción de máquina?</h4>
<p align=justify>Un programa que va a ejecutarse en un procesador consta de un conjunto de instrucciones almacenadas en memoria. Al principio de cada ciclo de instrucción, el procesador lee una instrucción de la memoria, el contador de programa almacena la dirección de la siguiente instrucción que se va a leer, la instrucción leída se carga dentro de un registro del procesador conocido como registro de instrucción. La instrucción contiene bits que especifican la acción que debe realizar el procesador. El procesador interpreta la instrucción y lleva a cabo la acción requerida. Estas acciones se dividen en cuatro categorías:</p>
 * <b>Procesador-memoria</b>. Se pueden transferir datos desde el procesador a la memoria o viceversa.
 * <b>Procesador-E/S</b>. Se pueden enviar datos a un dispositivo periférico o recibirlos desde el mismo, transfiriéndolos entre el procesador y un módulo de E/S.
 * <b>Procesamiento de datos</b>. El procesador puede realizar algunas operaciones aritméticas o lógicas sobre los datos.
 * <b>Control</b>. Una instrucción puede especificar que se va a alterar la secuencia de ejecución.

--

<h4>1.4 ¿Qué es una interrupción?</h4>
<p align=justify>Un mecanismo por el cual otros módulos (memoria y E/S) pueden interrumpir el secuenciamiento normal del procesador. Las interrupciones constituyen una manera de mejorar la utilización del procesador.
Tipos más comunes de interrupciones:</p>
 * <b>De programa</b>. Generada por alguna condición que se produce como resultado de la ejecución de una instrucción, tales como un desbordamiento aritmético, una división por cero, intento de ejecutar una instrucción de máquina ilegal, y referencias fuere del espacio de la memoria permitido para un usuario.
 * <b>Por temporizador</b>. Generada por un temporizador del procesador.
 * <b>De E/S</b>. Generada por un controlador de E/S para señalar la conclusión normal de una operación o para indicar diversas condiciones de error.
 * <b>Por fallo del hardware</b>. Generada por un fallo, como un fallo en el suministro de energía o un error de paridad en la memoria. 

<p align=justify>Para tratar las interrupciones, se añade una fase de interrupción al ciclo de instrucción. En la fase de interrupción, el procesador comprueba si se ha producido cualquier interrupción, hecho indicado por la presencia de una señal de interrupción. Si no hay interrupciones pendientes, el procesador continúa con la fase de búsqueda y lee la siguiente instrucción del programa actual. Si está pendiente una interrupción, el procesador suspende la ejecución del programa actual y ejecuta la rutina del manejador de interrupción (la rutina pertenece por lo general al SO). La rutina determina la naturaleza de la interrupción y realiza las acciones que se requieran. Cuando se completa la rutina del manejador de interrupción, el procesador puede reanudar la ejecución del programa de usuario en el punto de la interrupción.</p>

<p align="center">
<img src="https://s17.postimg.org/3jv9a8p4v/Interrupcion.png" width="500" height="300"</p>

--

<h4>1.5 ¿Cómo se tratan múltiples interrupciones?</h4>
<p align=justify>Hay dos enfoques para tratar las interrupciones múltiples. El primero es inhabilitar las interrupciones mientras se esté procesando una. Una interrupción inhabilitada quiere decir que el procesador ignorará la señal de interrupción. Si durante este tiempo se produce una interrupción, ésta generalmente quedará pendiente y será comprobada por el procesador después que éste habilite las interrupciones. De este modo, cuando un programa de usuario está ejecutándose y se produce una interrupción, se inhabilitan inmediatamente las interrupciones. Después de terminar la rutina que trata la interrupción, se habilitan las interrupciones antes de reanudar el programa de usuario y el procesador comprueba si se ha producido alguna interrupción adicional. Este enfoque es simple y elegante porque las interrupciones se tratan en un orden estrictamente secuencial. 
La limitación de este enfoque es que no tiene en cuenta las prioridades relativas o necesidades críticas en tiempo.<p> 
<p align=justify>Un segundo enfoque es definir prioridades para las interrupciones y permitir que una interrupción de una prioridad más alta pueda interrumpir a la rutina de tratamiento de una interrupción de prioridad más baja.</p>

--

<h4>1.6 ¿Qué características distinguen a los diversos elementos de una jerarquía de memoria?</h4>
<p align=justify>Hay un compromiso entre las tres características fundamentales de la memoria: <b>costo</b>, <b>capacidad</b> y <b>tiempo de acceso</b>. Se cumplen las siguientes relaciones:</p>
 * Cuanto menor tiempo de acceso, mayor costo por bit.
 * Cuanto mayor capacidad, menor costo por bit.
 * Cuanto mayor capacidad, menor velocidad de acceso.

<p align=justify>La solución consiste en no basarse en un único componente de memoria o en una solo tecnología, sino emplear una jerarquía de memoria. Según se desciende en la jerarquía, ocurre lo siguiente:</p>
  1. Disminución del coste por bit.   
  2. Aumento de la capacidad.   
  3. Aumento del tiempo de acceso.   
  4. Disminución de la frecuencia de acceso a la memoria por parte del procesador.

<p align="center">
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/59/Jerarquia_memoria.png/450px-Jerarquia_memoria.png" width="500" height="400"</p>

--

<h4>1.7 ¿Qué es una memoria cache?</h4>
<p align=justify>Para mantener a los microprocesadores funcionando a máxima velocidad se inserta una pequeña cantidad de memoria rápida entre la memoria principal lenta y el microprocesador. El objetivo es albergar las instrucciones que se repiten o los datos que se acceden más frecuentemente.
Cuanto más grande sea el cache, más tiempo estará el procesador a máxima velocidad, pero mayor será el consumo de potencia y de transistores.</p>

--

<h4>1.8 Enumere y defina brevemente las tres técnicas para las operaciones de E/S.</h4>
Hay tres técnicas para llevar a cabo las operaciones de E/S:
 * <p align=justify><b>E/S programada</b>. Cuando el procesador ejecuta un programa y encuentra una instrucción relacionada con la E/S, ejecuta esa instrucción generando un mandato al módulo de E/S apropiado. El módulo realiza la acción solicitada y fija los bits correspondientes en el registro de estado de E/S, pero no realiza ninguna acción para avisar al procesador. En concreto, no interrumpe al procesador. Por tanto, el procesador debe tomar un papel activo para determinar cuándo se completa la instrucción de E/S, comprobando periódicamente el estado del módulo de E/S hasta que encuentre que se ha completado la operación.</p>
<p align=justify>La desventaja es que el procesador tiene que esperar mucho tiempo hasta que el módulo de E/S correspondiente esté listo para la recepción o la transmisión de más datos. El procesador, mientras está esperando, debe comprobar repetidamente el estado del módulo. Como resultado, el nivel de rendimiento de todo el sistema se degrada.</p>
 * <p align=justify><b>E/S dirigida de interrupciones</b>. El procesador genera un mandato de E/S para un módulo y luego continúe realizando algún otro trabajo útil. El módulo de E/S interrumpirá más tarde al procesador para solicitar su servicio cuando esté listo para intercambiar datos con el mismo. El procesador ejecutará la transferencia de datos, y después reanudará el procedimiento previo.</p>
 * <p align=justify><b>Acceso directo a memoria</b>. Cuando el procesador desea leer o escribir un bloque de datos, genera un mandato al módulo de DMA, enviándole la siguiente información:</p>
  1. Si se trata de una lectura o de una escritura.
  2. La dirección del dispositivo de E/S involucrado.
  3. La posición inicial de memoria en la que se desea leer los datos o donde se quieren escribir.
  4. El número de palabras que se pretende leer o escribir.

<p align=justify>A continuación, el procesador continúa con otro trabajo. Ha delegado esta operación de E/S al módulo de DMA, que se ocupará de la misma. El módulo DMA transmitirá el bloque completo de datos, hacia la memoria o desde ella sin pasar a través del procesador.</p>

--

<h4>1.9 ¿Cuál es la diferencia entre la proximidad espacial y la temporal?</h4>
<p align=justify>El principio de proximidad, es un fenómeno según el cual, basándonos en el pasado reciente de un programa podemos predecir con una precisión razonable qué instrucciones y datos utilizará en un futuro próximo.
Los casos más importantes de proximidad son la proximidad espacial y la proximidad temporal.</p>
<p align=justify><b>Localidad Temporal</b>: si en un momento una posición de memoria particular es referenciada, entonces es muy probable que la misma ubicación vuelva a ser referenciada en un futuro cercano. Existe proximidad temporal entre las referencias adyacentes a la misma posición de memoria. En este caso es común almacenar una copia de los datos referenciados en caché para lograr un acceso más rápido a ellos.</p>
<p align=justify><b>Localidad Espacial</b>: si una localización de memoria es referenciada en un momento concreto, es probable que las localizaciones cercanas a ella sean también referenciadas pronto. Existe localidad espacial entre las posiciones de memoria que son referenciadas en momentos cercanos. En este caso es común estimar las posiciones cercanas para que estas tengan un acceso más rápido.</p>

---

<p align=center>[[Unidad 2]]</p>

