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



