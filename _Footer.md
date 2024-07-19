# Proyecto de Índice Invertido y Multidimensional

## Introducción
### Objetivo del Proyecto
El objetivo de este proyecto es entender y aplicar los algoritmos de búsqueda y recuperación de información basados en contenido. El proyecto se divide en dos partes: 
1. Construcción óptima de un índice invertido para tareas de búsqueda y recuperación en documentos de texto.
2. Construcción de una estructura multidimensional (RTree) para dar soporte a la búsqueda y recuperación eficiente de imágenes y audio usando vectores característicos.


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

#### KNN-sequential: 
Primero iniciamos nuestra lista vacia la cual será la respuesta. Luego recorreremos todos los puntos, en cada iteración sacaremos la distancia euclidiana del punto que tenemos con el que vamos estamos iterando, luego tendremos 2 caminos: 

1. Si aún quedan espacios en nuestra lista, osea que la longitud de esta es menor que k, simplemente añadimos el punto, teniendo en cuenta que nuestra lista es un maxheap, para que el mayor valor siempre esté arriba. 

2. Ya no quedan sitios en nuestro maxheap, por lo tanto comparamos la distancia la cual ingresase con la mayor distancia de nuestro maxheap, si la que está por ingresar es menor, realizamos un pop y luego un push en nuestro maxheap, por otro lado si es mayor no se realiza ningún cambio. 

Finalmente devolvemos la lista de IDs más cercanos.

![Index R-Tree](https://upload.wikimedia.org/wikipedia/commons/thumb/5/57/RTree-Visualization-3D.svg/400px-RTree-Visualization-3D.svg.png)


#### KNN-rtree: 
Primero tenemos que tener en consideración que el árbol ya está construido, esta búsqueda tendrá una variable que será la distancia al punto más alejado, inicialmente es INF y también tendremos nuestro maxheap vacio. La búsqueda se hará secuencial a los hijos del nodo actual donde estemos, iremos bajando en los nodos verificando que la distancia máxima actual es mayor a la distancia hacia el hijo del nodo actual, hasta encontrar las hojas. Una vez lleguemos a una hoja, entraremos sequencialmente a cada valor de esta y repetiremos los pasos que consideramos en la busqueda sequencial: 

1. Si aún quedan espacios en nuestra lista, osea que la longitud de esta es menor que k, simplemente añadimos el punto, teniendo en cuenta que nuestra lista es un maxheap, para que el mayor valor siempre esté arriba. 

2. Ya no quedan sitios en nuestro maxheap, por lo tanto comparamos la distancia la cual ingresase con la mayor distancia de nuestro maxheap, si la que está por ingresar es menor, realizamos un pop y luego un push en nuestro maxheap, por otro lado si es mayor no se realiza ningún cambio. 

Finalmente devolvemos la lista de IDs más cercanos.

### Análisis de la Maldición de la Dimensionalidad y Cómo Mitigarlo

La "maldición de la dimensionalidad" es un fenómeno que ocurre cuando el número de dimensiones en un espacio de datos es muy grande, lo que puede llevar a varios problemas en el análisis de datos y en la búsqueda de datos en índices multidimensionales. Este fenómeno afecta negativamente la eficiencia y la efectividad de muchos algoritmos que funcionan bien en espacios de baja dimensión.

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
Descripción del diseño de la interfaz gráfica de usuario (GUI), incluyendo un mini-manual de usuario.

### Mini-Manual de Usuario
Instrucciones básicas para el uso de la aplicación, explicando las principales funcionalidades y cómo interactuar con la GUI.

### Screenshots de la GUI
Imágenes de la interfaz gráfica que muestran diferentes vistas y funcionalidades de la aplicación.

### Análisis Comparativo Visual con Otras Implementaciones
Comparación visual de nuestra implementación con otras soluciones existentes, destacando las mejoras y ventajas.

## Experimentación
### Tablas y Gráficos de los Resultados Experimentales
Presentación de los resultados de los experimentos realizados, incluyendo tablas y gráficos que muestren el rendimiento y eficiencia de las técnicas implementadas.

### Análisis y Discusión
Discusión de los resultados obtenidos, análisis de la eficiencia y posibles áreas de mejora.

## Imágenes y Diagramas
Incluir diagramas explicativos y cualquier imagen que ayude a la comprensión del proyecto.
