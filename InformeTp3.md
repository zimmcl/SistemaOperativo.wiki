## Introducción
<p align=justify>El objetivo del trabajo práctico es el desarrollo de dos módulos para insertar en el kernel de linux. Estos módulos van a emular el funcionamiento de dos dispositivos de caracteres.</p>
<p align=justify>Uno de los dispositivos realizará una encriptación simple mediante la adición de un valor fijo de los caracteres que se escriben en el. El otro de los módulos realizará la desencriptación de los caracteres que se escriben en el, la cadena previamente encriptada.</p>

--
## Desarrollo
La estructura y contenido de los módulos es material extraído casi en su totalidad del tutorial [The Linux Kernel Module Programming Guide](http://tldp.org/LDP/lkmpg/2.6/html/). Fueron adicionadas dos funciones que realizan la encriptación y la desencriptación.

####Módulo encriptador
```C
/* Funcion que encripta el mensaje */
void encriptar_mensaje(void) {
	int k;
	for(k = 0; k < strlen(mensaje); k++) {
		mensaje_encriptado[k] = mensaje[k] + valor;
	}
}
```

####Módulo desencriptador
```C
/* Funcion que desencripta el mensaje */
void desencriptar_mensaje(void) {
	int k;
	for(k = 0; k < strlen(mensaje); k++) {
		mensaje_desencriptado[k] = mensaje[k] - valor;
	}
}
```

<p align=justify>A la hora de probar los módulos, se decidió crear 3 <code>scripts bash</code>, que automatizan la carga y descarga de los módulos, y el paso del mensaje a encriptar.</p>

---
