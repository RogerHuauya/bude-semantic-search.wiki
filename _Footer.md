# Proyecto de Índice Invertido y Multidimensional

## Introducción
### Objetivo del Proyecto
El objetivo de este proyecto es entender y aplicar los algoritmos de búsqueda y recuperación de información basados en contenido. El proyecto se divide en dos partes: 
1. Construcción óptima de un índice invertido para tareas de búsqueda y recuperación en documentos de texto.
2. Construcción de una estructura multidimensional (RTree) para dar soporte a la búsqueda y recuperación eficiente de imágenes y audio usando vectores característicos.

![idx](https://github.com/user-attachments/assets/fc4d6fa0-a7af-4150-b26e-b14dfa2ba1b4)


### Descripción del Dominio de Datos y la Importancia de Aplicar Indexación
El dominio de datos incluye grandes volúmenes de documentos textuales y objetos multimedia (imágenes y audio). La aplicación de técnicas de indexación es crucial para mejorar el rendimiento de las consultas y optimizar el uso de recursos. La indexación permite una búsqueda más rápida y eficiente, reduciendo significativamente el tiempo de respuesta y mejorando la precisión en la recuperación de información.

## Backend: Índice Invertido
### Construcción del Índice Invertido en Memoria Secundaria
1. Preparación y Preprocesamiento de Datos

La preparación de los datos implica la lectura de un archivo CSV que contiene las canciones de Spotify, donde cada fila representa una canción con sus respectivas letras. El preprocesamiento de los datos incluye la tokenización, eliminación de stopwords y stemming de las palabras en las letras de las canciones. Para ello, se utiliza el SnowballStemmer y la lista de stopwords del NLTK para el idioma inglés.

python
```
self.stemmer = SnowballStemmer(lang)  # Stemmer
self.stoplist = stopwords.words(lang)  # Stopwords
```

2. División de Datos en Bloques

Para manejar eficientemente grandes volúmenes de datos, los documentos se dividen en bloques. Cada bloque contiene un subconjunto de documentos, permitiendo la construcción del índice invertido de manera incremental y manejable.

python

```
chunks = pd.read_csv(read_path, chunksize=self.block_size, usecols=[index_col, 'language'])
```

3. Construcción del Índice Parcial

Dentro de cada bloque, se construye un índice parcial que mapea términos a sus respectivas frecuencias en los documentos. Estos índices parciales se ordenan y se guardan como archivos JSON, denominados "bloques".

python
```
partial_index: DefaultDict[str, Counter] = defaultdict(Counter)
# Procesamiento de cada documento dentro del bloque
for idx, doc in chunk[BM].iterrows():
    partial_counter = self.preprocess(doc.iloc[0])
    for word, tf in partial_counter.items():
        partial_index[word][idx] = tf
        self.df[word] += 1
# Guardar el índice parcial ordenado
ordered_partial_index = {term: dict(sorted(posting.items())) for term, posting in sorted(partial_index.items())}
self.write_block(ordered_partial_index, block_num=i, height=0)
```

4. Fusión de Bloques

Los bloques parciales se fusionan utilizando un algoritmo de merge. Este proceso combina los índices parciales en un índice global, manteniendo los datos ordenados y distribuidos en la cantidad de chunks requeridos.

python
```
self.merge_split()
```

### Ejecución Óptima de Consultas Aplicando Similitud de Coseno
1. Preprocesamiento de la Consulta

La consulta del usuario se preprocesa de manera similar a los documentos, incluyendo tokenización, eliminación de stopwords y stemming. Se genera un vector TF-IDF para la consulta basado en la frecuencia de términos en la consulta y el índice inverso.

python
```
query_counter = self.preprocess_query(query_str)
query_tf_idf = self.compute_query_tf_idf(query_counter, total_docs)
```

2. Recuperación de Documentos Relevantes

Se identifican los documentos relevantes que contienen los términos de la consulta. Este proceso involucra la carga de los bloques de índice correspondientes y la extracción de las frecuencias de términos.

python
```
relevant_docs = self.get_relevant_docs(list(query_counter.keys()))
```

3. Cálculo de Similitud de Coseno

Para cada documento relevante, se calcula la similitud de coseno entre el vector TF-IDF de la consulta y el vector TF-IDF del documento. Este cálculo permite identificar los documentos más similares a la consulta.

python
```
similarities = self.compute_cosine_similarity(query_tf_idf, relevant_docs, doc_norms)
```

4. Retorno de Resultados

Los documentos se ordenan en función de su similitud con la consulta y se devuelven los documentos más relevantes.

python
```
return heapq.nlargest(k, similarities, key=lambda x: x[1])
```

## Backend: Índice Multidimensional
### Descripción de la Técnica de Indexación de las Librerías Utilizadas
En cuanto al funcionamiento de la técnica de indexación, la documentación de la librería R-Tree nos dice lo siguiente: 
##### Estructura del Nodo

Cada nodo en un R-Tree puede ser un nodo interno o un nodo hoja. Los nodos internos contienen referencias a otros nodos y los nodos hoja contienen referencias a los objetos espaciales. Cada entrada en un nodo contiene:

    Un identificador de objeto o nodo.
    Un Rectángulo Delimitador Mínimo (MBR - Minimum Bounding Rectangle) que define los límites espaciales del objeto o de los nodos hijos.

##### Algoritmo de Inserción

    Selección del Nodo Hoja:
        Inicio en la Raíz: La inserción comienza en el nodo raíz.
        Descenso Recursivo: Se selecciona recursivamente el nodo hijo cuya MBR requiere la menor expansión para incluir el nuevo objeto. Esto minimiza el área total cubierta y la superposición de MBRs.

    Inserción en el Nodo Hoja:
        Espacio Disponible: Si el nodo hoja tiene espacio disponible (es decir, no ha alcanzado su capacidad máxima), el objeto se inserta directamente en este nodo.
        Nodo Lleno: Si el nodo hoja está lleno, se procede a dividir el nodo.

##### División (Split) de Nodos

Cuando un nodo se llena, se divide en dos nodos para mantener el árbol balanceado y eficiente:

    Selección de Entradas para la División:
        Se seleccionan dos entradas para ser las "semillas" de los nuevos nodos.
        Las entradas restantes se distribuyen entre los dos nuevos nodos, generalmente de manera que minimice la superposición de los MBRs.

    Creación de Nuevos Nodos:
        Las entradas seleccionadas se colocan en dos nuevos nodos.
        Los MBRs de los nuevos nodos se ajustan para reflejar las nuevas entradas.

    Propagación:
        Si la división de un nodo hoja provoca que su nodo padre también se llene, se repite el proceso de división en el nodo padre. Este proceso puede propagarse hasta la raíz del árbol.

##### Ajuste de MBRs

Después de insertar un objeto o dividir un nodo, los MBRs de los nodos ancestros se ajustan para reflejar los cambios. Esto se propaga hacia arriba en el árbol:

    Ajuste Local: El MBR del nodo actual se ajusta para incluir el nuevo objeto o las nuevas divisiones.
    Propagación Ascendente: Este ajuste se propaga hacia los nodos padres, ajustando sus MBRs para reflejar los cambios en sus nodos hijos.

### KNN Search
En ambos, en primer lugar nos aseguramos de bajar la dimensionalidad para no provocar la maldición de esta, más adelante explicamos qué significa esta y como se da. 


![rtr12](https://github.com/user-attachments/assets/8d21c438-757d-439a-82a6-cc2f78786bd3)

#### KNN-sequential: 
Primero iniciamos nuestra lista vacia la cual será la respuesta. Luego recorreremos todos los puntos, en cada iteración sacaremos la distancia euclidiana del punto que tenemos con el que vamos estamos iterando, luego simplemente lo añadimos a nuestra lista de respuesta con su respectiva distancia. Finalmente ordenamos la lista en base a las distancias y devolvemos del primer indice hasta el k-esimo.


![Index R-Tree](https://upload.wikimedia.org/wikipedia/commons/thumb/5/57/RTree-Visualization-3D.svg/400px-RTree-Visualization-3D.svg.png)


#### KNN-rtree: 
Primero tenemos que tener en consideración que el árbol ya está construido, esta búsqueda tendrá una variable que será la distancia al punto más alejado, inicialmente es INF y también tendremos nuestro maxheap vacio. La búsqueda se hará secuencial a los hijos del nodo actual donde estemos, iremos bajando en los nodos verificando que la distancia máxima actual es mayor a la distancia hacia el hijo del nodo actual, hasta encontrar las hojas. Una vez lleguemos a una hoja, entraremos sequencialmente a cada valor de esta y tendremos dos pasos a considerar: 

1. Si aún quedan espacios en nuestro maxheap, osea que la longitud de esta es menor que k, simplemente añadimos el punto con su distancia, teniendo en cuenta que el mayor valor siempre esté arriba. 

2. Ya no quedan sitios en nuestro maxheap, por lo tanto comparamos la distancia la cual ingresase con la mayor distancia de nuestro maxheap, si la que está por ingresar es menor, realizamos un pop y luego un push en nuestro maxheap, por otro lado si es mayor no se realiza ningún cambio. 

Finalmente devolvemos la lista de IDs más cercanos.

### Análisis de la Maldición de la Dimensionalidad y Cómo Mitigarlo

La "maldición de la dimensionalidad" es un fenómeno que ocurre cuando el número de dimensiones en un espacio de datos es muy grande, lo que puede llevar a varios problemas en el análisis de datos y en la búsqueda de datos en índices multidimensionales. Este fenómeno afecta negativamente la eficiencia y la efectividad de muchos algoritmos que funcionan bien en espacios de baja dimensión.

![i5_003](https://github.com/user-attachments/assets/68e83d9a-6012-4602-a9c0-a552088b7ef3)

#### Problemas Causados por la Maldición de la Dimensionalidad

1. **Aumento Exponencial del Volumen del Espacio**:
   - A medida que aumentan las dimensiones, el volumen del espacio crece exponencialmente. Esto significa que los datos se dispersan más y las distancias entre los puntos se vuelven menos significativas.
   
2. **Disminución de la Densidad de los Datos**:
   - En espacios de alta dimensión, los datos tienden a ser esparcidos, lo que puede hacer que cualquier punto de datos se vea como un "outlier".

3. **Degradación de las Métricas de Distancia**:
   - Las métricas de distancia como la distancia euclidiana se vuelven menos útiles porque la diferencia relativa entre las distancias se reduce. En alta dimensión, todas las distancias tienden a parecerse entre sí.

4. **Aumento de la Complejidad Computacional**:
   - Los algoritmos que dependen de cálculos de distancia y búsquedas vecinales pueden volverse prohibitivamente costosos en términos de tiempo y memoria.

#### Mitigación de la Maldición de la Dimensionalidad

Para contrarrestar estos problemas, se pueden aplicar varias técnicas:

1. **Reducción de Dimensionalidad**:
   - **Análisis de Componentes Principales (PCA)**: Reduce la dimensionalidad proyectando los datos a un espacio de menor dimensión que captura la mayor variabilidad de los datos. (La cual usamos en nuestro proyecto)
   - **t-Distributed Stochastic Neighbor Embedding (t-SNE)**: Técnica no lineal de reducción de dimensionalidad que es útil para la visualización de datos en 2 o 3 dimensiones.
   - **Autoencoders**: Redes neuronales que aprenden una representación de baja dimensión de los datos.

2. **Selección de Características**:
   - Elimina las características menos importantes o redundantes para reducir la dimensionalidad del espacio de datos.

3. **Uso de Métricas Apropiadas**:
   - **Distancia de Manhattan (L1)** o **Distancia de Chebyshev** pueden ser más adecuadas en espacios de alta dimensión en comparación con la distancia Euclidiana (L2).

4. **Estructuras de Datos Eficientes**:
   - **Árboles KD (KD-Trees)**: Funcionan bien en dimensiones moderadas (hasta 10-20 dimensiones).
   - **Árboles R (R-Trees)**: Útiles para consultas espaciales y trabajan bien en aplicaciones geoespaciales.
   - **LSH (Locality-Sensitive Hashing)**: Técnica de hashing que permite una búsqueda más rápida en espacios de alta dimensión.

5. **Normalización de Datos**:
   - Escalar las características para que tengan la misma importancia relativa puede ayudar a mitigar los efectos negativos de la dimensionalidad.


## Frontend
### Diseño de la GUI

El diseño de la interfaz gráfica de usuario (GUI) se realizó utilizando JavaScript y la librería React. El objetivo principal fue crear una interfaz intuitiva y amigable para el usuario, facilitando la interacción con las diferentes funcionalidades de la aplicación.

    React: Se eligió React por su capacidad para manejar interfaces de usuario dinámicas y su facilidad para crear componentes reutilizables.
    Axios: Utilizamos Axios para gestionar las solicitudes HTTP, permitiendo la comunicación eficiente con el backend.
    Manipulación de Archivos y Cámara: La manipulación de archivos y el acceso a la cámara se manejaron con componentes de React y APIs nativas de JavaScript, proporcionando una experiencia fluida y responsiva.

La GUI está diseñada para ser responsiva, adaptándose a diferentes tamaños de pantalla para asegurar una experiencia de usuario consistente en dispositivos móviles y de escritorio.


### Mini-Manual de Usuario
Home

En la sección Home, se presenta el nombre de la aplicación y los integrantes del equipo. Esta sección sirve como punto de entrada a la aplicación.

    Nombre de la Aplicación e Integrantes: Muestra el nombre del proyecto y los nombres de los miembros del equipo.

Natural Language

Esta sección permite a los usuarios ingresar consultas de lenguaje natural sobre una base de datos de letras de canciones de Spotify.

    Consulta de Lenguaje Natural: Los usuarios pueden escribir consultas en lenguaje natural para buscar en la base de datos.
    Top-k Respuestas: Permite especificar el número de respuestas que se desean obtener.
    Método de Indexación: Los usuarios pueden elegir el método de indexación deseado (Postgres o Custom).

Pasos para utilizar esta sección:

    Ingresar la consulta en el campo de texto.
    Especificar el número de respuestas deseadas en el campo "Top-k".
    Seleccionar el método de indexación.
    Hacer clic en el botón "Execute" para obtener los resultados.

Multimedia

En esta sección, los usuarios pueden ingresar imágenes o tomar fotos para que sean reconocidas y obtener información sobre ellas.

    Ingreso de Contenido Multimedia: Permite cargar imágenes o tomar fotos usando la cámara del dispositivo.
    Top-k Resultados: Especifica el número de resultados deseados.
    Método de Indexación: Seleccionar el método de indexación para la búsqueda.
    Filtrado de Variables: Ofrece la posibilidad de filtrar las variables entregadas por el backend para personalizar los resultados mostrados.

Pasos para utilizar esta sección:

    Cargar una imagen o tomar una foto.
    Especificar el número de resultados deseados en el campo "Top-k".
    Seleccionar el método de indexación.
    (Opcional) Filtrar las variables según las preferencias del usuario.
    Hacer clic en el botón "Execute" para obtener los resultados.


### Screenshots de la GUI

![screenshot_20240719_062715](https://github.com/user-attachments/assets/0a5aecc1-487c-4b85-b94d-3f004d0cf79f)

![screenshot_20240719_062721](https://github.com/user-attachments/assets/1e37d495-4661-48e0-a4a8-0e9b41285132)

![screenshot_20240719_062727](https://github.com/user-attachments/assets/c0baf479-9e4a-4e40-8c95-256c3a9c710d)


### Análisis Comparativo Visual con Otras Implementaciones
En esta sección se realiza una comparación visual de nuestra implementación con otras soluciones existentes, destacando las mejoras y ventajas que hemos incorporado.
Comparación de Interfaces

    Interfaz de Usuario: Nuestra interfaz es más intuitiva y fácil de usar en comparación con otras implementaciones que pueden ser más complicadas o menos atractivas visualmente.
    Experiencia de Usuario: Nos enfocamos en crear una experiencia de usuario fluida, con tiempos de respuesta rápidos y una navegación sencilla.
    Responsividad: A diferencia de algunas otras implementaciones que pueden no estar optimizadas para dispositivos móviles, nuestra aplicación se adapta a diferentes tamaños de pantalla, proporcionando una experiencia consistente.

Funcionalidades Adicionales

    Descarga de Resultados en JSON: A diferencia de algunas otras aplicaciones, permitimos a los usuarios descargar los resultados en formato JSON, facilitando el análisis y la manipulación de datos.
    Filtrado de Variables: Ofrecemos la posibilidad de filtrar las variables entregadas por el backend, lo que permite a los usuarios personalizar los resultados según sus necesidades específicas.

## Experimentación
### Tablas y Gráficos de los Resultados Experimentales
Presentación de los resultados de los experimentos realizados, incluyendo tablas y gráficos que muestren el rendimiento y eficiencia de las técnicas implementadas.

La siguiente tabla compara el tiempo de ejecución (en segundos) para la búsqueda K-Nearest utilizando un R-tree versus una búsqueda secuencial a diferentes valores de K.

| K value | Top-K-tree | Sequential |
|--------------|--------------|--------------|
| 5 | 0.00326 | 0.09807 |
| 50 | 0.00671 | 0.14304 |
| 500 | 0.01044 | 0.17004 |
| 1000 | 0.03004 | 0.22070 |
| 2000 | 0.05893 | 0.60314 |

Los resultados muestran que la búsqueda con Top-K-tree es consistentemente más rápida que la búsqueda secuencial para todos los valores de K. A medida que el valor de K aumenta, el tiempo de ejecución también incrementa, pero la búsqueda secuencial experimenta un crecimiento más significativo en el tiempo de ejecución en comparación con el R-tree.

La siguiente tabla muestra los tiempos de ejecución (en milisegundos) de nuestro índice invertido personalizado ("MyIndex") en comparación con el índice de PostgreSQL para diferentes tamaños de N.

| N  | MyIndex (Time) | PostgreSQL |
|----|----------------|-----------------------------|
| 1000  |671.612 ms|    13.524 ms  |
| 2000  |681.134 ms|    15.813 ms  |
| 4000  |681.871 ms|    16.312 ms  |
| 8000  |691.241 ms|    18.954 ms  |
| 16000 |745.314 ms|    21.538 ms  |
| 32000 |779.091 ms|    27.358 ms  |
| 64000 |836.413 ms|    38.912 ms  |

Los resultados indican que el índice de PostgreSQL es significativamente más rápido que nuestro índice invertido personalizado en todas las pruebas de tamaño N. La diferencia en rendimiento se debe a las técnicas avanzadas de optimización y gestión de datos que PostgreSQL implementa, lo que le permite manejar grandes volúmenes de datos de manera más eficiente.

En resumen, estos resultados experimentales destacan la eficiencia de los índices R-tree sobre las búsquedas secuenciales y la superioridad del índice de PostgreSQL en comparación con nuestro índice invertido personalizado.

### Análisis y Discusión
1. Vemos que el K-Nearest Search del Rtree funciona más rápido que su búsqueda sequencial. 

El gráfico compara el rendimiento de tres métodos de búsqueda: K-R-tree, búsqueda secuencial y PostgreSQL, para diferentes valores de K. Se observa que el R-tree es significativamente más rápido que la búsqueda secuencial, especialmente para valores bajos de K, aunque su tiempo de ejecución aumenta con K. PostgreSQL, por otro lado, mantiene un rendimiento constante y eficiente, siendo más rápido que el R-tree y la búsqueda secuencial para valores altos de K. En resumen, la búsqueda secuencial siendo la menos eficiente en todos los casos.El gráfico compara el rendimiento de tres métodos de búsqueda: R-tree, búsqueda secuencial y PostgreSQL, para diferentes valores de K. Se observa que el R-tree es significativamente más rápido que la búsqueda secuencial, aunque su tiempo de ejecución aumenta con K. PostgreSQL, por otro lado, mantiene un rendimiento constante y eficiente, siendo más rápido que el R-tree y la búsqueda secuencial para valores altos de K. En resumen, PostgreSQL es la opción más adecuada para grandes valores de K, mientras que el R-tree es excelente para valores más bajos, con la búsqueda secuencial siendo la menos eficiente en todos los casos.

![Screenshot from 2024-07-19 23-39-43](https://github.com/user-attachments/assets/b7a572f4-8ea1-4896-bf7a-f1a60340d66e)



2. El gráfico muestra una comparación de rendimiento entre nuestro InvertedIndex y PostgreSQL en función del número de entradas (N). Se observa que el InvertedIndex (línea azul) tiene tiempos de ejecución significativamente mayores que PostgreSQL (línea roja) para todos los tamaños de N evaluados. Mientras que PostgreSQL mantiene un tiempo de respuesta constante y bajo, alrededor de 40 ms incluso con el aumento del tamaño de los datos, MyIndex muestra un incremento gradual en el tiempo de ejecución, alcanzando aproximadamente 836 ms para 64,000 entradas. Esto indica que PostgreSQL es mucho más eficiente y escalable en comparación con MyIndex.

![Screenshot from 2024-07-19 11-12-03](https://github.com/user-attachments/assets/5046b90b-996a-4b35-97fb-c0ddf05bbb89)

### Vídeo Experimental (+1 PC3)
Probamos los índices del proyecto con imágenes aleatorias. Además estos también son probados con una foto tomada desde la web-cam en tiempo real, esto último se aprecia en el minuto [4:22](https://www.youtube.com/watch?v=GpGeudxMFps&t=262s)
[Click aquí para ver el vídeo](https://www.youtube.com/watch?v=GpGeudxMFps&t=253s)


Agradecimientos: A nuestro profesor Heider Sánchez, por la dedicación que mostró durante la enseñanza de esta materia.

![hei](https://github.com/user-attachments/assets/0292cc7b-2b0d-4319-a26f-6fc00fa244b2)

Gracias profe!
