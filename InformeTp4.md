## Introducción
Malloc es la función para alojar bloques de memoria en un programa C.   
<p align=justify>Codificamos un malloc básico para entender los conceptos subyacentes, que pueden ser útiles para entender como es manejada la memoria.
Cada proceso tiene su espacio de dirección virtual traducida dinamicamente en dirección física. Este espacio esta dividido en varias partes, algo para el código, una pila donde se guardan los datos locales y volátiles, algo de espacio para las constantes y las variables globales y un espacio desorganizado para los datos del programa llamado <code><b>the heap</b></code>; este es un espacio continuo de memoria con 3 limites, un punto de inicio, un limite máximo y un punto final llamado <code><b>break</b></code>. <code><b>El break</b></code> marca el final del espacio de memoria mapeado, esto es, la parte del espacio de direcciones virtuales que tiene correspondencia en la memoria real.</p>

## Desarrollo

### Encontrar un fragmento - Algoritmo first_fit
<p align=justify>Empezamos por la dirección de la base de la estructura y verificamos cada fragmento, el primero que tenga el tamaño requerido y este libre lo seleccionamos.</p>

```C
struct s_block *encontrar_bloque_libre(struct s_block **last, size_t size) {
  struct s_block *current = base;

  /* Recorro la lista desde la base buscando un bloque que este libre
     y que su tamaño sea mayor o igual al tamaño necesitado  */
  while (current && !(current->free && current->size >= size)) {
    *last = current;
    current = current->next;
  }

  /* Retorno un bloque si lo encontré o NULL */
  return current;
}
```

### Extender la estructura
<p align=justify>Al principio o cuando no haya un fragmento de igual o mayor tamaño al que necesitamos; movemos el break e inicializamos un nuevo bloque, actualizando el campo next.</p>

```C
struct s_block *extender_heap(struct s_block *last, size_t size) {
  /* Creo un nuevo bloque */
	struct s_block *block;

  /* Obtengo el break y coloco el bloque ahí */
  block = sbrk(0);
  /* Intento aumentar el break en el tamaño requerido,
     mas el tamaño del bloque */
  void *request = sbrk(size + BLOCK_SIZE);

  /* Si no se pudo aumentar el break, retorno NULL, hubo un error */
  if (request == (void*) -1) {
    return NULL;
  }

  /* Si no es la primera vez, actualizo el next del último */
  if (last) {
    last->next = block;
    block->index = last->index+1;
  }

  /* Actualizo el tamaño, el siguiente, el anterior y el estado (free) del nuevo bloque */
  block->size = size;
  block->next = NULL;
  block->prev = last;
  block->free = 0;

  /* Retorno el bloque recientemente alocado */
  return block;
}
```

### Dividir un bloque.
<p align=justify>Para no perder espacio dividimos el bloque y con la parte que no utilizamos creamos un bloque nuevo liberado.</p>

```C
void dividir_bloque(struct s_block *block, size_t size) {
  /*Guardo el tamaño total del bloque actual*/
  size_t total_size = block->size;

  /* Creo un bloque nuevo, que comience despues que
     termine la primera parte del bloque dividido */
  struct s_block *nuevo = (struct s_block *) block->data + size;

  /* Si el bloque completo tenia un siguiente */
  if(block->next) {
    /* Pongo el siguiente del nuevo, como el siguiente del anterior */
    nuevo->next = block->next;

    /* Y el anterior del siguiente del nuevo como el nuevo */
    nuevo->next->prev = nuevo;
  }

  /* El nuevo tamaño del bloque "block" es size */
  block->size = size;
  /* Y el siguiente bloque es el "nuevo" */
  block->next = nuevo;

  /* El tamaño del nuevo es el tamaño total del anterior menos el tamaño
     del bloque, y el tamaño de la memoria utilizada en la primera division */
  nuevo->size = total_size - size - BLOCK_SIZE;

  /* Pongo al anterior del nuevo, como el original */
  nuevo->prev = block;
  /* Y lo marco como libre */
  nuevo->free = 1;

}
```

### Función malloc
<p align=justify>Le pasamos como parámetro el tamaño de espacio que necesitamos, verificamos si es o no la primera vez que llamamos a la función; si falla retornamos NULL.</p>

```C
void *malloc(size_t size) {
	struct s_block *block, *last;

  /* Alineo el tamaño requerido al múltiplo de 4 más cercano */
  size = alinear4(size);

  /* Controlo que el tamaño sea positivo */
  if (size <= 0) {
    return NULL;
  }

  if (!base) {
    /* Si base es NULL, es la primera vez que se llama a malloc() */
    /* Como es la primera vez, llamo a extender_heap */
    block = extender_heap(NULL, size);
    if (!block) {
      /* Si ocurrio algún error, salgo */
      return NULL;
    }
    /* Coloco al nuevo bloque como la base de la lista */
    base = block;
  } else {
    /* Si no es la primera vez que se llama malloc() */

    /* Veo si hay un bloque libre del tamaño requerido o mayor */
    /* Para esto, recorro la lista desde el principio (First Fit) */
    last = base;
    block = encontrar_bloque_libre(&last, size);
    if (!block) {
      /* Si no se encontro nigún bloque, llamo a extender_heap */
      block = extender_heap(last, size);
      if (!block) {
        /* Si hubo un error, salgo de la función */
        return NULL;
      }
    } else {
        /* Si se encontro un bloque libre, me fijo que sea del tamaño necesario */
        if((block->size - size) >= BLOCK_SIZE + 4) {
          /* Y divido, tomo el espacio que necesito y armo otro bloque con el resto */
          dividir_bloque(block, size);
        }

        /* Pongo el bloque que estaba libre, como ocupado */
        block->free = 0;
    }
  }

  return(block + 1);
}
```

### Fusión
<p align=justify>Función que utiliza el free para unir los bloques libres que estén juntos.</p>

```C
struct s_block *fusionar_bloques (struct s_block *block) {
  /* Me fijo si el bloque tiene un siguiente y está libre*/
  if (block->next && block->next ->free ){
    /* Fusiono ambos bloques */
    block->size += BLOCK_SIZE + block->next ->size;
    block->next = block->next->next;
    if (block->next) {
      /* Pongo al anterior del siguiente como el actual */
      block->next->prev = block;
    }
  }

  return (block);
}
```

### Funcion free
<p align=justify>Verificamos el puntero y obtenemos el fragmento correspondiente, lo marcamos como libre y lo fusionamos si es posible; también intentamos liberar memoria si estamos al final de la estructura.</p>

```C
void free(void *ptr) {
  /* Controlo que el puntero pasado no sea NULL */
  if (!ptr) {
    return;
  }

  /* Obtengo el puntero al bloque apuntado por "ptr" */
  struct s_block *block = obtener_puntero_bloque(ptr);

  /* Marco el bloque como libre */
  block->free = 1;

  /* Veo si hay bloques libres antes o después, intento fusionarlos */
  if(block->prev && block->prev->free) {
    block = fusionar_bloques(block->prev);
  }

  if(block->next) {
    block = fusionar_bloques(block);
  } else {
    /* Se llego al final de la lista */
    if (block->prev) {
    	/* Libera el final de la estructura*/
    	block->prev->next = NULL;
    }else
    {
    	/* No hay mas bloques*/
    	base = NULL;
    	brk(block);
    }
  }
}

```

--

## Aplicación

Alocamos 4 bloques

```console
Ingrese el tamaño de memoria a alocar: 140
Desea alocar otro bloque de memoria? Si[1] No[0]: 1
Ingrese el tamaño de memoria a alocar: 80
Desea alocar otro bloque de memoria? Si[1] No[0]: 1
Ingrese el tamaño de memoria a alocar: 70
Desea alocar otro bloque de memoria? Si[1] No[0]: 1
Ingrese el tamaño de memoria a alocar: 250
Desea alocar otro bloque de memoria? Si[1] No[0]: 0
Bloques de memoria alocada:
+----------+----------+----------+------------+------------+------------+
| Nº Bloque |  Tamaño |    Libre |   Anterior |     Actual |  Siguiente |
+----------+----------+----------+------------+------------+------------+
|        0 |      140 |       No |      (nil) |  0x192e000 |  0x192e0b4 |
|        1 |       80 |       No |  0x192e000 |  0x192e0b4 |  0x192e12c |
|        2 |       72 |       No |  0x192e0b4 |  0x192e12c |  0x192e19c |
|        3 |      252 |       No |  0x192e12c |  0x192e19c |      (nil) |
+----------+----------+----------+------------+------------+------------+
```

Liberamos el bloque 0
```console
Libero bloques con free():
Ingrese el N° Bloque a liberar: 0
Desea liberar otro bloque de memoria? Si[1] No[0]: 0
Bloques de memoria alocada:
+----------+----------+----------+------------+------------+------------+
| Nº Bloque |  Tamaño |    Libre |   Anterior |     Actual |  Siguiente |
+----------+----------+----------+------------+------------+------------+
|        0 |      140 |       Si |      (nil) |  0x13ed000 |  0x13ed0b4 |
|        1 |       80 |       No |  0x13ed000 |  0x13ed0b4 |  0x13ed12c |
|        2 |       72 |       No |  0x13ed0b4 |  0x13ed12c |  0x13ed19c |
|        3 |      252 |       No |  0x13ed12c |  0x13ed19c |      (nil) |
+----------+----------+----------+------------+------------+------------+
```
Liberamos el bloque 1. Éste se fusionara con el bloque 0 que esta libre.
```console
Libero bloques con free():
Ingrese el N° Bloque a liberar: 1
Desea liberar otro bloque de memoria? Si[1] No[0]: 0
Bloques de memoria alocada:
+----------+----------+----------+------------+------------+------------+
| Nº Bloque |  Tamaño |    Libre |   Anterior |     Actual |  Siguiente |
+----------+----------+----------+------------+------------+------------+
|        0 |      260 |       Si |      (nil) |  0x13ed000 |  0x13ed12c |
|        1 |       72 |       No |  0x13ed000 |  0x13ed12c |  0x13ed19c |
|        2 |      252 |       No |  0x13ed12c |  0x13ed19c |      (nil) |
+----------+----------+----------+------------+------------+------------+
```
Alocamos un espacio de 40. El bloque 0 se dividirá en dos bloques.
```console
Ingrese el tamaño de memoria a alocar: 40
Desea alocar otro bloque de memoria? Si[1] No[0]: 0
Bloques de memoria alocada:
+----------+----------+----------+------------+------------+------------+
| Nº Bloque |  Tamaño |    Libre |   Anterior |     Actual |  Siguiente |
+----------+----------+----------+------------+------------+------------+
|        0 |       40 |       No |      (nil) |  0x13ed000 |  0x13ed664 |
|        1 |      180 |       Si |  0x13ed000 |  0x13ed664 |  0x13ed12c |
|        2 |       72 |       No |  0x13ed664 |  0x13ed12c |  0x13ed19c |
|        3 |      252 |       No |  0x13ed12c |  0x13ed19c |      (nil) |
+----------+----------+----------+------------+------------+------------+
```
Alocamos memoria mayor al tamaño del bloque libre.
```console
Ingrese el tamaño de memoria a alocar: 300
Desea alocar otro bloque de memoria? Si[1] No[0]: 0
Bloques de memoria alocada:
+----------+----------+----------+------------+------------+------------+
| Nº Bloque |  Tamaño |    Libre |   Anterior |     Actual |  Siguiente |
+----------+----------+----------+------------+------------+------------+
|        0 |       40 |       No |      (nil) |  0x1078000 |  0x1078664 |
|        1 |      180 |       Si |  0x1078000 |  0x1078664 |  0x107812c |
|        2 |       72 |       No |  0x1078664 |  0x107812c |  0x107819c |
|        3 |      252 |       No |  0x107812c |  0x107819c |  0x10782c0 |
|        4 |      300 |       No |  0x107819c |  0x10782c0 |      (nil) |
+----------+----------+----------+------------+------------+------------+
```
---