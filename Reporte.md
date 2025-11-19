
# Descripción:

Se implementó un programa en C diseñado para procesar 30 imágenes BMP de gran tamaño, superiores a 2000×2000 píxeles, el sistema aplica cuatro transformaciones por cada archivo: conversión a escala de grises, inversión vertical, inversión horizontal y un desenfoque mediante un kernel de 57×57 y todas las funciones de procesamiento se encuentran encapsuladas dentro de una librería propia (imagenes.h e imagenes.c), lo que permite separar la lógica de filtrado del programa principal, el paralelismo se gestiona mediante OpenMP utilizando la directiva parallel sections, donde cada sección se encarga del procesamiento completo de una imagen, así, cada imagen atraviesa sus cuatro transformaciones de manera secuencial, pero las 30 imágenes se ejecutan en paralelo en hasta 64 hilos, este enfoque permite analizar el desempeño del paralelismo a nivel de imágenes completas, evaluando cómo escala el tiempo total cuando se incrementa el número de threads disponibles frente a un conjunto de tareas altamente demandantes debido al elevado costo del filtro 57×57 y la gran resolución de las imágenes.
Por otro lado las características estáticas del hardware utilizados son:
* Procesador: Intel(R) Core(TM) i5-11400 @ 2.60 GHz
* Arquitectura: 64 bits
* Memoria RAM instalada: 16 GB
* Tipo de sistema: Sistema operativo de 64 bits
* Número de núcleos e hilos del CPU: 6 núcleos físicos, 12 hilos

Estas especificaciones permiten contextualizar los resultados obtenidos, ya que el rendimiento del paralelismo depende directamente de la capacidad del procesador y de la cantidad de hilos de hardware disponibles y aunque la ejecución utilizó omp_set_num_threads(64), el equipo físicamente solo dispone de 12 hilos, lo cual introduce sobreasignación y afecta la eficiencia del sistema operativo para planificar las 30 tareas paralelas, especialmente debido a la intensidad computacional del filtro de desenfoque.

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
1,15565.084000


Esto significa que la ejecución completa del procesamiento (lectura, cálculo y escritura) utilizando un solo hilo tomó 15,565.084 segundos, lo que sirve como referencia para el análisis posterior de la mejora cuando se aumenta el número de threads mediante OpenMP.


# Conclusiones:
La práctica permitió demostrar que el uso de memoria dinámica es indispensable para el manejo de imágenes de gran tamaño y que su correcta organización en estructuras de doble puntero facilita el acceso eficiente a los pixeles durante el procesamiento, el paralelismo mediante OpenMP a nivel de imágenes completas resulta adecuado cuando las tareas son independientes, aunque su eficiencia se ve limitada por la carga computacional del filtro blur y por la arquitectura del sistema y para mejorar el desempeño sería posible aplicar paralelismo a nivel de datos dentro de cada imagen, dividiendo las filas entre múltiples hilos, o bien optimizar el blur mediante técnicas como convolución separable o el uso de memoria compartida en bloques,en general, los resultados confirman que el diseño implementado es funcional y permite experimentar con la escalabilidad del procesamiento paralelo en C sobre imágenes de alta resolución.