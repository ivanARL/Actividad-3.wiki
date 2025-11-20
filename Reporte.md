
# Descripción:

Este proyecto implementa un sistema de procesamiento masivo de imágenes BMP que aplica cuatro transformaciones intensivas: conversión a escala de grises, inversión vertical, inversión horizontal y un filtro blur de 57×57 y cada una de estas funciones se encuentra encapsulada dentro de una librería personalizada (imagenes.c e imagenes.h), lo que permite aislar la lógica del procesamiento y facilitar su reutilización, un aspecto fundamental del funcionamiento de la librería es el uso de memoria dinámica mediante malloc(), ya que las imágenes empleadas superan los 2000×2000 píxeles y requieren almacenamiento flexible, la librería reserva memoria para representar la imagen como una matriz bidimensional, donde cada entrada contiene una fila completa del BMP. Esto se logra mediante un doble puntero, que se construye así

```c
unsigned char** buffer = (unsigned char**)malloc(height * sizeof(unsigned char*));
for (int i = 0; i < height; i++) {
    buffer[i] = (unsigned char*)malloc(row_padded);
    fread(buffer[i], sizeof(unsigned char), row_padded, image);
}
```

Las librerías estándar de C y OpenMP trabajan directamente sobre estos bloques asignados en el heap, los hilos no generan copias de los datos; simplemente acceden a los buffers ya existentes, lo cual mejora el rendimiento, pero exige un diseño cuidadoso para evitar condiciones de carrera,por esta razón, en el filtro blur se duplica la imagen original antes de modificarla:

```c
unsigned char** copia = (unsigned char**)malloc(height * sizeof(unsigned char*));
for (int i = 0; i < height; i++) {
    copia[i] = (unsigned char*)malloc(row_padded);
    memcpy(copia[i], buffer[i], row_padded);
}

```
Este mecanismo garantiza que los hilos puedan leer datos sin interferencias mientras otros hilos escriben los resultados procesados y el programa principal ejecuta 30 imágenes en paralelo utilizando #pragma omp parallel sections, donde cada sección procesa una imagen completa a través de las cuatro transformaciones internas, aunque se configuraron 64 hilos, el hardware disponible (Intel i5-11400 con 12 hilos físicos) obliga al sistema operativo a realizar sobreasignación, afectando la planificación y provocando cambios de contexto, lo cual resulta relevante para el análisis de rendimiento.

# Metodología

El sistema se diseñó dividiendo el procesamiento en dos niveles:

* Nivel estructural: carga y almacenamiento flexible de la imagen en memoria mediante arreglos dinámicos creados con malloc().

* Nivel de paralelismo: ejecución simultánea de hasta 30 imágenes mediante OpenMP y parallel sections.

El doble puntero usado para representar la imagen permite manipular cada fila de forma independiente y esta estructura hace posible que cada hilo trabaje en zonas distintas sin generar conflictos, en el caso del blur, donde cada píxel depende de su vecindad, se crea una copia interna de la imagen que sirve como fuente para evitar condiciones de carrera:

```c
unsigned char** copia = (unsigned char**)malloc(height * sizeof(unsigned char*));
for (int i = 0; i < height; i++) {
    copia[i] = (unsigned char*)malloc(row_padded);
    memcpy(copia[i], buffer[i], row_padded);
}

```

El número de hilos está controlado explícitamente mediante omp_set_num_threads(), pero aunque se utilizaron 64 hilos en ejecución, el procesador solo dispone de 12 hilos físicos, provocando sobrecarga por programación del sistema operativo y permite observar:

* Saturación del CPU

* Cambios de contexto excesivos

* Competencia por memoria caché

* Pérdida de eficiencia al superar los hilos de hardware
 
```c
omp_set_num_threads(64);

```

el sistema en realidad ejecuta solo 12 hilos simultáneos, asignando el resto como procesos en espera, esta decisión se tomó para observar cuándo la sobreasignación deja de mejorar el rendimiento.

Por otro lado, se eligió paralelismo a nivel de tareas (cada imagen es una tarea completa) en vez de dividir cada imagen entre hilos por las siguientes razones:

* Las imágenes son independientes → no requieren sincronización entre hilos.

* Evita dividir matrices de millones de píxeles, lo cual complicaría la gestión de límites y caché.

* El blur 57×57 es extremadamente costoso, por lo que tener 30 imágenes ejecutándose en paralelo maximiza la utilización del CPU.

* El paralelismo por datos dentro de blur ya existe mediante parallel for, por lo que combinar ambos niveles podría saturar el sistema.

Las partes críticas de la paralelización, son principalmente en los bucles internos, por ejemplo en el blur:

```c
#pragma omp parallel for
for (int y = 0; y < height; y++) {
    for (int x = 0; x < width; x++) {
        // Cálculo del promedio del kernel
    }
}

```

Cada hilo procesa filas independientes; el acceso al buffer está cuidadosamente estructurado para evitar colisiones.

# Resultados
Durante la ejecución, cada sección procesó correctamente la imagen, demostrando que la memoria dinámica asignada mediante malloc() permitió que los hilos trabajaran de forma independiente sin interferencias, el sistema fue capaz de ejecutar simultáneamente hasta 30 tareas intensivas, cada una realizando las cuatro operaciones sobre imágenes de alta resolució, el filtro blur con kernel 57×57 fue la operación más pesada, representando el mayor consumo de tiempo en cada sección, debido a que para cada pixel se calcula un promedio dentro de una vecindad de más de 3200 elementos, el tiempo total no disminuyó de forma lineal al aumentar el número de hilos; en configuraciones superiores al número real de núcleos, se observaron aumentos en tiempo por saturación del sistema operativo, cambios de contexto, competencia por recursos de memoria y variabilidad en acceso a disco y entre los errores identificados en la medición se encuentran fluctuaciones en el uso del CPU y el impacto del caché por el acceso intensivo a matrices grandes, el paralelismo permitió una reducción significativa y durante las pruebas se midió el tiempo total de ejecución del procesamiento de imágenes usando distintos números de hilos.
Los valores obtenidos fueron exportados en formato CSV, y el registro relevante es el siguiente:

threads,total_seconds
2820.084000


Esto significa que la ejecución completa del procesamiento (lectura, cálculo y escritura) utilizando un solo hilo tomó 2820.084 segundos, lo que sirve como referencia para el análisis posterior de la mejora cuando se aumenta el número de threads mediante OpenMP.


# Conclusiones:
La práctica permitió demostrar que el uso de memoria dinámica es indispensable para el manejo de imágenes de gran tamaño y que su correcta organización en estructuras de doble puntero facilita el acceso eficiente a los pixeles durante el procesamiento, el paralelismo mediante OpenMP a nivel de imágenes completas resulta adecuado cuando las tareas son independientes, aunque su eficiencia se ve limitada por la carga computacional del filtro blur y por la arquitectura del sistema y para mejorar el desempeño sería posible aplicar paralelismo a nivel de datos dentro de cada imagen, dividiendo las filas entre múltiples hilos, o bien optimizar el blur mediante técnicas como convolución separable o el uso de memoria compartida en bloques,en general, los resultados confirman que el diseño implementado es funcional y permite experimentar con la escalabilidad del procesamiento paralelo en C sobre imágenes de alta resolución.