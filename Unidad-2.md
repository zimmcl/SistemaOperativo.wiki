<h2 align=center><u>UNIDAD 2</u></h2>

<h4>2.1 ¿Cuáles son los tres objetivos de diseño de un sistema operativo?</h4>
<p align=justify>Un sistema operativo es un programa que controla la ejecución de aplicaciones y programas y que actúa como interfaz entre las aplicaciones y el hardware del computador. Se puede considerar que un sistema operativo tiene los siguientes tres objetivos:</p>
 1. <b>Facilidad de uso</b>. Un sistema operativo facilita el uso de un computador. Oculta los detalles del hardware al programador o usuario y le proporciona una interfaz apropiada para utilizar el sistema. Actúa como mediador, haciendo más fácil al usuario final el acceso y uso de las utilidades y servicios.
 2. <b>Eficiencia</b>. Un sistema operativo permite que los recursos de un sistema de computación se puedan utilizar de una manera eficiente.
 3. <b>Capacidad para evolucionar</b>. Un sistema operativo se debe construir de tal forma que se puedan desarrollar, probar e introducir nuevas funciones en el sistema sin interferir con su servicio.

--

<h4>2.2 ¿Qué es el núcleo de un sistema operativo?</h4>
<p align=justify>Un <b>núcleo</b> o <b>kernel</b>  es un software que constituye una parte fundamental del sistema operativo, y se define como la parte que se ejecuta en modo privilegiado (conocido también como modo núcleo). Es el principal responsable de facilitar a los distintos programas acceso seguro al hardware de la computadora o en forma básica, es el encargado de gestionar recursos, a través de servicios de llamada al sistema. Como hay muchos programas y el acceso al hardware es limitado, también se encarga de decidir qué programa podrá usar un dispositivo de hardware y durante cuánto tiempo, lo que se conoce como multiplexado.</p>

--

<h4>2.3 ¿Qué es la multiprogramación?</h4>
<p align=justify>Se denomina multiprogramación a una técnica por la que dos o más procesos (programas o tareas) pueden alojarse en la memoria principal y ser ejecutados concurrentemente por el procesador o CPU.</p>
<p align=justify>Con la multiprogramación, la ejecución de los procesos (o hilos) se va solapando en el tiempo a tal velocidad, que causa la impresión de realizarse en paralelo (simultáneamente). Se trata de un paralelismo simulado, dado que la CPU sólo puede trabajar con un proceso cada vez (el proceso activo). De ahí que, en rigor, se diga que la CPU ejecuta «concurrentemente» (no simultáneamente) varios procesos; en un lapso de tiempo determinado, se ejecutarán alternativamente partes de múltiples procesos cargados en la memoria principal.</p> 
<p align=justify>En los antiguos sistemas monoprogramados, cuando un proceso en ejecución requería hacer uso de un dispositivo de E/S, el procesador quedaba ocioso mientras el proceso permaneciese en espera y no retomara su ejecución. En cambio, en un sistema multiprogramado, cuando un proceso Px concluye o se bloquea (en espera de una operación de E/S), el núcleo del sistema operativo toma el control de la CPU para efectuar lo que se denomina un «cambio de contexto», a fin de dar turno a otro proceso Py para que se ejecute. Nótese que cuando el proceso Px recupere su turno, reanudará su ejecución justo en el punto exacto en que se interrumpió. Este mecanismo supone un mejor reparto de la carga de trabajo y un mayor aprovechamiento de la CPU, lo que redunda en un mayor rendimiento del sistema.</p>

--

<h4>2.4 ¿Qué es un proceso?</h4>
<p align=justify>Un proceso puede informalmente entenderse como un programa en ejecución. Formalmente un proceso es <i>"Una unidad de actividad que se caracteriza por la ejecución de una secuencia de instrucciones, un estado actual, y un conjunto de recursos del sistema asociados"</i>.</p>
<p align=justify>Cada proceso tiene su contador de programa, registros y variables, aislados de otros procesos, incluso siendo el mismo programa en ejecución 2 veces. Cuando este último caso sucede, el sistema operativo usa la misma región de memoria de código, debido a que dicho código no cambiará, a menos que se ejecute una versión distinta del programa.
Los procesos son gestionados por el sistema operativo y están formados por:</p>
 * Las instrucciones de un programa destinadas a ser ejecutadas por el microprocesador.
 * Su estado de ejecución en un momento dado, esto es, los valores de los registros de la unidad central de procesamiento para dicho programa.
 * Su memoria de trabajo (memoria crítica), es decir, la memoria que ha reservado y sus contenidos.
 * Otra información que permite al sistema operativo su planificación.

<p align=justify>Un proceso se rige en pequeñas porciones, conocidas como páginas, y cada proceso tiene su propia tabla de paginación, fungiendo como una optimización del sistema operativo ante los fallos de página.
Esta definición varía ligeramente en el caso de sistemas operativos multihilo, donde un proceso consta de uno o más hilos, la memoria de trabajo (compartida por todos los hilos) y la información de planificación. Cada hilo consta de instrucciones y estado de ejecución.</p>

--

<h4>2.5 ¿Cómo utiliza el sistema operativo el contexto de ejecución de un proceso?</h4>
<p align=justify>El contexto es el mínimo conjunto de datos utilizado por una tarea que debe ser guardado para permitir su interrupción en un momento dado, y una posterior continuación desde el punto en el que fue interrumpida en un momento futuro. El concepto de contexto toma significado con las tareas que se pueden interrumpir, donde al producirse la interrupción el procesador guarda el contexto y procede a ejecutar la rutina de atención a la interrupción.</p>

--

<h4>2.6 Liste y explique brevemente cinco responsabilidades relacionadas con la gestión de almacenamiento de un sistema operativo típico.</h4>
El sistema operativo tiene cinco responsabilidades principales de gestión de almacenamiento:
 * <b>Aislamiento de procesos</b>: el SO debe evitar que los procesos independientes interfieran en la memoria de otro proceso, tanto datos como instrucciones.
 * <b>Asignación y gestión automática</b>: los procesos deben tener una asignación dinámica de memoria por demanda. El SO debe lograr aumentar la eficiencia, asignando memoria a los trabajos sólo cuando se necesiten.
 * <b>Soporte a la programación modular</b>: los programadores deben ser capaces de definir módulos de programación y crear, destruir, y alterar el tamaño de los módulos dinámicamente.
 * <b>Protección y control de acceso</b>: la compartición de memoria, en cualquier nivel de la jerarquía de memoria, permite que un programa direccione un espacio de memoria a otro proceso. El SO debe permitir que varios usuarios puedan acceder de distintas formas a porciones de memoria.
 * <b>Almacenamiento a largo plazo</b>: se requiere el almacenamiento de la información durante largos periodos de tiempo, después de que el computador se haya apagado.

--

<h4>2.7 Explique la distinción entre una dirección real y una dirección virtual.</h4>
 * Direcciones físicas: son aquellas que referencian alguna posición en la memoria física.
 * Direcciones lógicas: son las direcciones utilizadas por los procesos. Sufren una serie de transformaciones, realizadas por el procesador (la MMU), antes de convertirse en direcciones físicas.

--

<h4>2.8 Describa la técnica de planificación round-robin o turno rotativo.</h4>
<p align=justify>Es un método para ejecutar diferentes procesos de manera concurrente. Para la utilización equitativa de los recursos del equipo, se limita cada proceso a un pequeño período (quantum), y luego suspendiendo este proceso para dar oportunidad a otro proceso y así sucesivamente.</p>

--

<h4>2.9 Explique la diferencia entre un núcleo monolítico y un micronúcleo.</h4>

<b>Núcleo Monolítico</b>:

<b>Microkernel</b>:


--

<h4>2.10 ¿En qué consiste el uso de multihilos y multithreading?</h4>

---
<p align=center>[[Unidad 1]] | [[Unidad 3]]</p>