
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
El diseño del programa se basó en separar la lógica de lectura, almacenamiento y filtrado de imágenes mediante una librería modular, para cada imagen BMP, el programa abre el archivo en modo binario, lee el encabezado de 54 bytes y obtiene el ancho y alto, después calcula el tamaño real de cada fila (row_padded), incluyendo los bytes de relleno requeridos por el formato BMP, la lectura de los pixeles se realiza mediante memoria dinámica utilizando malloc(). Primero se reserva un arreglo de punteros de tamaño height, y posteriormente cada puntero se asocia a un bloque independiente de memoria capaz de almacenar una fila completa de la imagen, esta estructura doble permite representar la imagen como una matriz de bytes donde cada pixel contiene sus componentes B, G y R, la lectura se realiza así:

```c
unsigned char** buffer = (unsigned char**)malloc(height * sizeof(unsigned char*));
for (int i = 0; i < height; i++) {
    buffer[i] = (unsigned char*)malloc(row_padded);
    fread(buffer[i], sizeof(unsigned char), row_padded, image);
}


```
Una vez cargados los datos, cada función aplica su transformación recorriendo memoria fila por fila, en el blur se crea una copia adicional mediante memcpy() para evitar modificaciones simultáneas durante el cálculo:

```c
unsigned char** copia = (unsigned char**)malloc(height * sizeof(unsigned char*));
for (int i = 0; i < height; i++) {
    copia[i] = (unsigned char*)malloc(row_padded);
    memcpy(copia[i], buffer[i], row_padded);
}


```

El procesamiento paralelo se implementó usando #pragma omp parallel sections y se declararon 30 secciones, cada una encargada de procesar una imagen completa mediante las cuatro transformaciones secuenciales. Las entradas del experimento fueron 30 imágenes BMP originales, y las salidas consistieron en 120 archivos resultantes, las pruebas se ejecutaron configurando OpenMP para utilizar 64 hilos, independientemente del número de núcleos físicos del equipo, con el fin de evaluar el comportamiento bajo sobreasignación de tareas, el tiempo total se midió mediante omp_get_wtime() alrededor del bloque de paralelismo.


# Resultados
Durante la ejecución, cada sección procesó correctamente la imagen, demostrando que la memoria dinámica asignada mediante malloc() permitió que los hilos trabajaran de forma independiente sin interferencias, el sistema fue capaz de ejecutar simultáneamente hasta 30 tareas intensivas, cada una realizando las cuatro operaciones sobre imágenes de alta resolució, el filtro blur con kernel 57×57 fue la operación más pesada, representando el mayor consumo de tiempo en cada sección, debido a que para cada pixel se calcula un promedio dentro de una vecindad de más de 3200 elementos, el tiempo total no disminuyó de forma lineal al aumentar el número de hilos; en configuraciones superiores al número real de núcleos, se observaron aumentos en tiempo por saturación del sistema operativo, cambios de contexto, competencia por recursos de memoria y variabilidad en acceso a disco y entre los errores identificados en la medición se encuentran fluctuaciones en el uso del CPU y el impacto del caché por el acceso intensivo a matrices grandes, el paralelismo permitió una reducción significativa y durante las pruebas se midió el tiempo total de ejecución del procesamiento de imágenes usando distintos números de hilos.
Los valores obtenidos fueron exportados en formato CSV, y el registro relevante es el siguiente:

threads,total_seconds
2820.084000


Esto significa que la ejecución completa del procesamiento (lectura, cálculo y escritura) utilizando un solo hilo tomó 2820.084 segundos, lo que sirve como referencia para el análisis posterior de la mejora cuando se aumenta el número de threads mediante OpenMP.


# Conclusiones:
La práctica permitió demostrar que el uso de memoria dinámica es indispensable para el manejo de imágenes de gran tamaño y que su correcta organización en estructuras de doble puntero facilita el acceso eficiente a los pixeles durante el procesamiento, el paralelismo mediante OpenMP a nivel de imágenes completas resulta adecuado cuando las tareas son independientes, aunque su eficiencia se ve limitada por la carga computacional del filtro blur y por la arquitectura del sistema y para mejorar el desempeño sería posible aplicar paralelismo a nivel de datos dentro de cada imagen, dividiendo las filas entre múltiples hilos, o bien optimizar el blur mediante técnicas como convolución separable o el uso de memoria compartida en bloques,en general, los resultados confirman que el diseño implementado es funcional y permite experimentar con la escalabilidad del procesamiento paralelo en C sobre imágenes de alta resolución.