En la carpeta indicada como path de salida de la ejecución en los parámetros de entrada del programa, se crea una carpeta cuyo nombre corresponda con la fecha actual (incluyendo hora, minutos y segundos). Dentro de esta nueva carpeta se crea un fichero llamado resultados.csv, con un resumen de los resultados obtenidos, y una carpeta modelos donde se almacenan todos los modelos que se han entrenado durante el proceso.

## Fichero resultados.csv
Este fichero contiene el identificador del resultado, la configuración de la red y el coste obtenido para esta en el entrenamiento. Los campos del fichero csv son:
* `id solucion`: identificador de la solución, con este campo se podrá enlazar y obtener el modelo guardado en la carpeta modelos
* `epochs`: número de _epochs_ usadas en el entrenamiento
* `layerSize`: tamaño de salida usado para el entrenamiento
* `learningRate`: valor de _learning rate_ usando en el entrenamiento
* `minLearningRate`: valor de _minLearningRate_ usado en el entrenamiento
* `minWordFrecueny`: valor de _minWordFrecuency_ usado en el entrenamiento
* `widowsSize`: valor de _windoswSize_ usado en el entrenamiento
* `coste`: coste obtenido para la sulución

## Carpeta de modelos
En esta carpeta se almacena los modelos de _Doc2Vec_ obtenidos en cada solución. El nombre de cada uno de los modelos almacenados comienza por el identificador de la solución, seguido de `__modelDoc2vec`. Por ejememplo, el fichero `2__modelDoc2vec`, corresponde al modelos entrenado para solución número 2, permientiendo buscar en el fichero `resultados.csv` en el campo `id solución` para poder ver el coste asociado o sus hyperparametros.