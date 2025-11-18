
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
El proyecto utiliza procesamiento manual de archivos BMP y almacenamiento dinámico para manejar imágenes grandes (más de 2000×2000 píxeles), a continuación se describe cómo el código reserva, gestiona y procesa memoria, ejemplificado con las funciones reales implementadas en imagenes.c.

## Lectura del archivo BMP y uso de memoria dinámica

Cada función (bmp_grises, bmp_flip_vertical, bmp_flip_horizontal, bmp_blur_omp) sigue el mismo patrón:

1. Leer encabezado BMP (54 bytes)
unsigned char header[54];
fread(header, sizeof(unsigned char), 54, image);
