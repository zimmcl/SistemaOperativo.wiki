<h2 align=center><u>UNIDAD 1</u></h2>
<p align=justify><i>Un sistema operativo explota los recursos hardware de uno o más procesadores para proporcionar un conjunto de servicios a los usuarios del sistema. El sistema operativo también gestiona la memoria secundaria y los dispositivos de E/S para sus usuarios.</i></p>
--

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

<h4>1.2 Defina las dos categorías principales de los registros del procesador.</h4>

**Registros visibles para el usuario**. Accesibles por medio del lenguaje máquina ejecutado por el procesador. Los tipos de registros que están normalmente disponibles son:
 * Registros de datos.
 * Registros de dirección. Contienen direcciones de memoria principal de datos e instrucciones.

**Registros de control y estado**. Usados por el procesador para controlar su operación y por rutinas privilegiadas del SO para controlar la ejecución de programas.
 * Contador de programa (PC). Contiene la dirección de la próxima instrucción que se leerá de la memoria.
 * Registro de instrucción (IR). Contiene la última instrucción leída.
 * Palabra de estado del programa (PSW). Contiene información de estado.

<h4>1.3 En términos generales, ¿cuáles son las cuatro acciones distintas que puede especificar una instrucción de máquina?</h4>
<p align=justify>Un programa que va a ejecutarse en un procesador consta de un conjunto de instrucciones almacenadas en memoria. Al principio de cada ciclo de instrucción, el procesador lee una instrucción de la memoria, el contador de programa almacena la dirección de la siguiente instrucción que se va a leer, la instrucción leída se carga dentro de un registro del procesador conocido como registro de instrucción. La instrucción contiene bits que especifican la acción que debe realizar el procesador. El procesador interpreta la instrucción y lleva a cabo la acción requerida. Estas acciones se dividen en cuatro categorías:</p>
 * <b>Procesador-memoria</b>. Se pueden transferir datos desde el procesador a la memoria o viceversa.
 * <b>Procesador-E/S</b>. Se pueden enviar datos a un dispositivo periférico o recibirlos desde el mismo, transfiriéndolos entre el procesador y un módulo de E/S.
 * <b>Procesamiento de datos</b>. El procesador puede realizar algunas operaciones aritméticas o lógicas sobre los datos.
 * <b>Control</b>. Una instrucción puede especificar que se va a alterar la secuencia de ejecución.

