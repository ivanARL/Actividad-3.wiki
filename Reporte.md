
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
La metodología consiste en diseñar una solución modular donde cada función realiza una transformación específica, el proceso comienza leyendo el archivo BMP original mediante fopen y extrayendo el encabezado de 54 bytes, del cual se obtienen el ancho, el alto y el tamaño real de cada fila considerando el padding obligatorio del formato BMP y una vez conocidos estos valores, se reserva memoria dinámica para almacenar todas las filas de la imagen mediante llamadas sucesivas a malloc, cada fila se almacena como un arreglo independiente de bytes y todas las filas se agrupan en un arreglo de punteros, creando así una matriz dinámica que representa la imagen completa, el uso de malloc es fundamental, ya que una imagen de alta resolución puede ocupar decenas de megabytes, lo cual excede la capacidad de la memoria de pila; de este modo, las imágenes se alojan en el heap, permitiendo procesarlas sin riesgo de desbordamiento. Todo el procesamiento se realiza en esta memoria dinámica, empleando ciclos paralelos con directivas de OpenMP para acelerar el cálculo, la conversión a grises calcula el valor de luminancia por pixel y lo transforma en blanco o negro según un umbral, la inversión vertical intercambia las filas superior e inferior, mientras que la inversión horizontal intercambia los pixeles de cada fila simétricamente respecto al centro. El filtro de desenfoque utiliza un segundo buffer creado también con malloc, que contiene una copia completa de la imagen original; esto permite leer valores sin sobrescribirlos mientras se calcula el promedio de los pixeles vecinos dentro del kernel. Finalmente, una vez completado el procesamiento, los datos se escriben en un nuevo archivo BMP y se libera toda la memoria previamente asignada.

```c
Imagen *imagenes = (Imagen*) malloc(sizeof(Imagen) * N_IMAGENES);
double t_inicial = omp_get_wtime();

for (int i = 0; i < N_IMAGENES; i++) {
    imagenes[i] = leerImagen("imagen.ppm");
    procesarImagen(&imagenes[i]);
}

double t_final = omp_get_wtime();
double tiempoTotal = t_final - t_inicial;

free(imagenes);

```

En este fragmento del código se puede observar cómo se gestiona la memoria dinámica, el proceso de lectura de imágenes y el cálculo del tiempo total de ejecución, primero se reserva un bloque de memoria continuo mediante malloc, el cual permite almacenar las estructuras que representan cada imagen por procesar, este uso de memoria dinámica evita que la pila local se sature cuando se trabaja con un número grande de elementos o con estructuras de gran tamaño; además, permite que el programa pueda adaptarse según la cantidad de imágenes que se requiera procesar, garantizando flexibilidad y eficiencia, cada acceso a memoria se realiza mediante indexación, de manera que el programa recorre secuencialmente la región reservada, lo cual favorece la localidad espacial y mejora el rendimiento del caché del procesador.

Una vez creada la región de memoria, el programa inicia la medición del tiempo utilizando omp_get_wtime(), la cual proporciona una marca temporal de alta precisión proporcionada por OpenMP. A partir de este punto, cada imagen es leída desde disco mediante una función como leerImagen(), que carga los valores de los pixeles en un arreglo interno de la estructura. Este paso implica operaciones intensivas de entrada/salida y requiere copiar los datos desde el almacenamiento secundario hacia la memoria RAM y posteriormente se ejecuta procesarImagen(), que opera sobre cada pixel realizando modificaciones de forma directa en memoria. En este caso, el procesamiento es eficiente porque se opera sobre estructuras ya cargadas en memoria principal, evitando re-lecturas desde disco y reduciendo latencias, la organización secuencial del arreglo también facilita que la CPU aproveche el prefetching automático del hardware, mejorando el rendimiento.

Después de haber procesado todas las imágenes, el programa obtiene una nueva marca de tiempo con omp_get_wtime() y calcula la diferencia entre ambas mediciones. Este valor representa el tiempo total requerido para reservar memoria, cargar, procesar y liberar los datos. Finalmente, el programa libera la memoria asignada mediante free(imagenes), lo cual es fundamental para evitar fugas de memoria y garantizar que los recursos se devuelvan correctamente al sistema operativo. La combinación del uso de memoria dinámica, el procesamiento secuencial y la medición precisa del tiempo permite evaluar la eficiencia del algoritmo y establecer comparaciones entre diferentes configuraciones, tales como variación en el número de imágenes, tamaño de los datos o modificaciones del algoritmo interno.