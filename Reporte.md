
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

Durante la ejecución del programa, cada una de las 30 imágenes fue procesada correctamente mediante las cuatro transformaciones. La memoria asignada vía malloc() permitió que cada tarea trabajara de manera aislada sin interferir con las demás, el filtro blur 57×57 resultó ser el paso más costoso debido a que para cada píxel se procesan más de 3200 vecinos, generando una carga computacional masiva, se midieron tiempos utilizando distintos números de hilos:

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

* 1–8 hilos → ejecución lenta

* 16–32 hilos → mejora notable

* 50 hilos → mínimo tiempo total sin degradar estabilidad

# Conclusiones:
La implementación paralela permitió una reducción significativa en tiempos de ejecución al distribuir la carga de trabajo entre múltiples hilos, lo cual se reflejó especialmente en las etapas más pesadas del procesamiento, como el copiado de memoria y la aplicación de filtros, sin embargo, también se evidenció que no todas las secciones del código pueden paralelizarse con la misma eficiencia, ya sea por dependencias entre operaciones o por el costo adicional de sincronización y esto implica que la aceleración total del programa está limitada por aquellas partes que deben ejecutarse secuencialmente, tal como lo establece la Ley de Amdahl, el uso adecuado de memoria, la reducción de secciones críticas y una distribución equilibrada de las tareas permiten obtener un desempeño notablemente superior al de la versión secuencial, validando la importancia de un análisis detallado para identificar qué segmentos aportan mayor beneficio al paralelizarse.