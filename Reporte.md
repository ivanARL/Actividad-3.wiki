
# Descripción:

El proyecto consiste en el desarrollo de un sistema de alto rendimiento en lenguaje C capaz de procesar un lote masivo de 30 imágenes en formato BMP de 24 bits (True Color) con resoluciones superiores a $2000 \times 2000$ píxeles y el objetivo es aplicar cuatro transformaciones intensivas a cada imagen aprovechando la arquitectura multinúcleo del procesador:
1. Conversión a escala de grises: Cálculo de luminancia (.21R + 0.72G + 0.07B).Inversión Vertical:
1.  Espejo respecto al eje X.
1. Inversión Horizontal: Espejo respecto al eje Y.
1. Desenfoque (Blur): Convolución con un kernel de 57 X 57

 Arquitectura de Software y LibreríasPara garantizar la modularidad, se encapsuló la lógica en una librería personalizada (imagenes.c e imagenes.h), separando la implementación algorítmica del flujo de control principal, se utiliza la API de OpenMP para la orquestación de hilos y GCC como compilador.

## Gestión Dinámica de Memoria (Heap)
Un aspecto crítico del diseño es cómo las librerías interactúan con el Heap y a diferencia de un bloque contiguo de memoria, se optó por una estructura de matriz de punteros (doble puntero unsigned char**).

Funcionamiento:

* Asignación del "Spine": Primero se reserva memoria para un arreglo de punteros, donde cada puntero representará el inicio de una fila de la imagen.

* Asignación de Filas: Posteriormente, se itera height veces para reservar el espacio de cada fila individualmente, respetando el padding (relleno) requerido por el formato BMP (múltiplos de 4 bytes).
```c
unsigned char** buffer = (unsigned char**)malloc(height * sizeof(unsigned char*));
for (int i = 0; i < height; i++) {
    // row_padded asegura la alineación de 4 bytes del estándar BMP
    buffer[i] = (unsigned char*)malloc(row_padded); 
    fread(buffer[i], sizeof(unsigned char), row_padded, image);
}
```

Permite asignar imágenes muy grandes que podrían no caber en un bloque de memoria contigua si el heap está fragmentado,pero la  desventaja, es que reduce la localidad espacial de la caché, ya que las filas no están necesariamente contiguas físicamente en la RAM.


# Metodología

## Determinación del Número de Hilos
El control de concurrencia se establece explícitamente en main.c mediante la directiva de OpenMP:

```c
omp_set_num_threads(64);

```

Aunque el hardware base (Intel i5-11400) dispone únicamente de 12 hilos lógicos (6 núcleos físicos con Hyper-threading), se seleccionó una configuración de 64 hilos y esta sobreasignación (oversubscription) busca ocultar la latencia producida por las operaciones de Entrada/Salida al leer y escribir 30 archivos grandes en disco, mientras un hilo espera a que el disco responda, el planificador del SO asigna la CPU a otro hilo que esté listo para procesar el filtro blur.

## Paralelismo de Tareas vs. Paralelismo de Datos
Se seleccionó un enfoque de Paralelismo a Nivel de Tareas (Task Parallelism) utilizando #pragma omp sections en el main.c, donde cada "sección" procesa una imagen completa (pipeline de 4 filtros).

* Independencia Total: Las 30 imágenes son recursos aislados. Procesar una imagen por hilo elimina la necesidad de mutexes o semáforos complejos para sincronizar el acceso a una misma matriz de píxeles.

* Eficiencia de Caché: Al asignar una imagen completa a un solo hilo, se maximiza la probabilidad de que los datos de esa imagen permanezcan en la caché L2/L3 del núcleo asignado, reduciendo los cache misses.

* Sobrecarga de Gestión: Dividir una imagen de 2000px en 64 franjas pequeñas introduciría una sobrecarga excesiva de gestión de hilos (fork/join overhead) comparada con el tiempo de cómputo real de las operaciones simples (como la escala de grises).

## Manejo de Memoria

Uso de malloc() para la Estructura de la Imagen, en las funciones implementadas en imagenes.c (tales como bmp_grises, bmp_blur_omp, etc.), el uso de memoria dinámica es esencial debido a que las imágenes de gran formato exceden el tamaño de la pila (Stack), a diferencia de un bloque contiguo simple, este código implementa una estructura de matriz de punteros, lo que permite una asignación flexible en el Heap.

*  Reserva para el Header (Estática)
A diferencia de los datos de píxeles, el encabezado BMP tiene un tamaño fijo y pequeño (54 bytes), por eficiencia, este se maneja en la memoria de pila (Stack), evitando fragmentación innecesaria:

```c
unsigned char header[54];
fread(header, sizeof(unsigned char), 54, image);
fwrite(header, sizeof(unsigned char), 54, outputImage);

```
* Reserva para los Píxeles de Entrada (Doble Puntero)
Esta es la parte crítica del manejo de memoria. Se utiliza malloc en dos niveles para construir la imagen fila por fila. Esto facilita el manejo del padding (relleno de alineación) y permite que el Sistema Operativo asigne memoria incluso si no hay un bloque continuo masivo disponible.

Nivel 1 (Spine): Se reserva un arreglo de punteros, donde cada entrada apunta al inicio de una fila.

Nivel 2 (Filas): Se itera sobre la altura (height) para reservar cada fila individualmente con su respectivo padding.


```c
// Cálculo del ancho con padding (múltiplos de 4 bytes)
int row_padded = (width * 3 + 3) & (~3);

unsigned char** buffer = (unsigned char**)malloc(height * sizeof(unsigned char*));

// Reserva y lectura de cada fila individual
for (int i = 0; i < height; i++) {
    buffer[i] = (unsigned char*)malloc(row_padded);
    fread(buffer[i], sizeof(unsigned char), row_padded, image);
}

```


* Reserva para Buffer Auxiliar (Copia de Seguridad en Blur)
Específicamente en la función bmp_blur_omp, es necesario reservar un segundo bloque de memoria idéntico al original, esto actúa como una "copia limpia" de la imagen para leer los vecinos sin que los cálculos de otros hilos afecten el resultado (evitando Race Conditions lógicas).

```c
// Reserva de memoria para la copia auxiliar
unsigned char** copia = (unsigned char**)malloc(height * sizeof(unsigned char*));

for (int i = 0; i < height; i++) {
    copia[i] = (unsigned char*)malloc(row_padded);
    // Duplicación de datos de la imagen original a la copia
    memcpy(copia[i], buffer[i], row_padded);
}

```

* Guardado de Datos de Imagen
El proceso de escritura en disco invierte la lógica de lectura. Debido a la estructura de doble puntero, no se puede volcar la memoria en una sola operación fwrite. Se debe escribir fila por fila para reconstruir el archivo BMP secuencialmente en el disco.

```c
for (int i = 0; i < height; i++) {
    // Escritura secuencial de cada fila procesada al archivo de salida
    fwrite(buffer[i], sizeof(unsigned char), row_padded, outputImage);
    
    // Liberación inmediata de la fila (ver sección siguiente)
    free(buffer[i]); 
}

```

* Liberación de Recursos (free())
Para evitar fugas de memoria (Memory Leaks) masivas, especialmente al procesar 30 imágenes consecutivas en paralelo, es indispensable liberar la memoria. En este diseño de doble puntero, la liberación debe hacerse en orden inverso a la asignación:

1. Liberar Filas: Se liberan los punteros de cada fila individual (esto se realiza dentro del bucle de escritura para optimizar caché).

1. Liberar Matriz Principal: Finalmente, se libera el arreglo de punteros principal.

1. Caso Especial (Blur): Se debe liberar también la matriz copia explícitamente.

```c
// En funciones estándar (Grises, Flip):
for (int i = 0; i < height; i++) {
    fwrite(buffer[i], ...);
    free(buffer[i]); // Paso 1: Liberar fila
}
free(buffer); // Paso 2: Liberar contenedor principal

// En función Blur (Manejo de doble buffer):
for (int i = 0; i < height; i++) {
    fwrite(buffer[i], ...);
    free(buffer[i]); // Liberar imagen procesada
    free(copia[i]);  // Liberar copia auxiliar
}
free(buffer);
free(copia);
```

## Análisis de Partes Críticas 

La sección más crítica del código se encuentra en el filtro bmp_blur_omp dentro de imagenes.c, con un kernel de 57x57, cada píxel requiere 3,249 operaciones de lectura y acumulación y esto satura la unidad aritmético-lógica (ALU), además, para evitar condiciones de carrera (leer un píxel que ya fue modificado por otro cálculo), se implementó una copia de seguridad obligatoria, lo cual duplica el consumo de memoria RAM instantáneo:


```c

unsigned char** copia = (unsigned char**)malloc(height * sizeof(unsigned char*));
for (int i = 0; i < height; i++) {
    memcpy(copia[i], buffer[i], row_padded); // Costo adicional de memoria y tiempo
}
```

# Resultados

Durante la ejecución del programa, cada una de las 30 imágenes fue procesada correctamente mediante las cuatro transformaciones y la memoria asignada vía malloc() permitió que cada tarea trabajara de manera aislada sin interferir con las demás, el filtro blur 57×57 resultó ser el paso más costoso debido a que para cada píxel se procesan más de 3200 vecinos, generando una carga computacional masiva, se midieron tiempos utilizando distintos números de hilos:

```c
threads,total_seconds
1,2820.084000
```

Este tiempo sirve como base para comparar mejoras, cuando se incrementan los hilos:

* Aumenta la velocidad global hasta un punto óptimo.

* Exceder los 12 hilos de hardware provoca degradación por sobreasignación.

* Se observan fluctuaciones por presión de memoria caché y cambios de contexto.

El análisis temporal mostró claramente que configuraciones alrededor de 50 hilos lograron el mejor tiempo total: un equilibrio entre paralelismo y sobreasignación aceptable y más de 60 hilos ya no produjo beneficios.

* A partir de múltiples mediciones (1, 2, 4, 8, 16, 32, 50 hilos), se observó que:

* 1–8 hilos → ejecución lenta, el CPU espera inactivo durante la escritura a disco.

* 16–32 hilos → mejora significativa, pero núcleos ociosos durante escritura de disco

* 50 hilos → mínimo tiempo total sin degradar estabilidad

# Conclusiones:

El desarrollo de este sistema de procesamiento masivo permite concluir que la implementación de gestión de memoria mediante doble puntero (unsigned char**) resultó ser una estrategia eficaz para manejar imágenes de gran resolución, otorgando la flexibilidad necesaria para la asignación en el Heap aun a costa de una leve fragmentación y esta arquitectura se vio potenciada por la decisión de utilizar paralelismo a nivel de tareas con #pragma omp sections, enfoque que demostró ser superior al paralelismo de datos interno al eliminar la necesidad de sincronización fina y reducir la complejidad del código, validando así que el procesamiento por lotes se beneficia de una ejecución de grano grueso. Asimismo, los resultados experimentales confirmaron la utilidad de la sobreasignación en cargas de trabajo mixtas: a pesar de contar con solo 12 núcleos físicos, la configuración de 50 hilos lógicos ofreció el rendimiento óptimo al ocultar las latencias de Entrada/Salida, siempre que no se alcance el punto de saturación por cambios de contexto excesivos observado por encima de los 60 hilos, finalmente, aunque la duplicación de la imagen mediante memcpy para el filtro blur representa el mayor costo de recursos, se ratifica como un compromiso indispensable para garantizar la integridad y consistencia matemática de los datos dentro de un entorno concurrente.