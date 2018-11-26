1. Algoritmo Floyd Warshall.
Algoritmo usado específicamente para encontrar la ruta más corta entre dos nodos de un grafo. El algoritmo primeramente crea una matriz de rutas por defecto.
![](https://github.com/Skryfall/CarpoolingTEC/blob/master/images/Tabla%20por%20defecto.PNG)

Luego, se basa en el grafo para realizar una matriz con la distancia que existe entre cada uno de los nodos.

![](https://github.com/Skryfall/CarpoolingTEC/blob/master/images/Grafo.PNG)

Ahora, compara cada fila y columna. En el caso en el que el dato que está en la intersección sea más grande que la suma de la fila y columna que está comparando, el algoritmo cambia el valor de la intersección por la suma. También cambia la fila y columna de la interseccion en la matriz de rutas por la fila en la que está comparando.

![](https://github.com/Skryfall/CarpoolingTEC/blob/master/images/Comparacion.PNG)

El algoritmo termina cuando compare todas las filas y columnas. El resultado será la matriz de rutas totalmente modificada.

