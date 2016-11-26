<h1 align="center">Lab4: Gestión de Memoria</h1>

<h3>Asignación de memoria</h3>
<p align=justify>Es el proceso de encontrar un bloque de memoria libre lo suficientemente grande para alocar un Bloque de memoria. El bloque libre se divide (si es necesario) con el bloque de tamaño correcto marcado como <i>asignado</i>.
El bloque restante (si lo hay) se marca como <i>libre</i>.</p>

<h3>Brk() y sbrk()</h3>
{texto}

<h3>Ejemplo de malloc</h3>
```C
#include <sys/types.h>
#include <unistd.h>
void *malloc(size_t size)
{
  void *p;
  p = sbrk (0);
  /* If sbrk fails , we return NULL */
  if (sbrk(size) == (void*)-1) return NULL;
  return p;
}
```

<h3>Liberar un bloque de memoria</h3>
{texto}

--
<h3>Tareas:</h3>
Implementar malloc y libre
* Cualquier política de asignación de memoria:
 * best_fit, 
 * first_fit, 
 * next_fit, 
 * worst_fit.
* Describir la memoria como una estructura:
 * Estructura de doble enlace de lista libre