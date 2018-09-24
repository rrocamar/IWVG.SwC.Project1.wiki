# Point
Clase que representa un punto en el espacio euclídeo de dos dimensiones.

## Métodos:
#### public double module() 
* devuelve el módulo del punto.
#### public double phase() 
* devuelve la fase.
#### public translateOrigin(Point origin)
* traslada el punto al origen que se le pasa por parámetro.
#### public int getX()
* devuelve la coordenada X.
#### public int getY()
* devuelve la coordenada Y.
#### public int getQuadrant() - devuelve un entero con el cuadrante en el que se encuentra el punto.
* Devuelve 0 si está en el origen de coordenadas o sobre alguno de los ejes. (La coordenada x o y son iguales a 0)
* Devuelve 1 si está en el primer cuadrante (La coordenada x e y son positivos ambas).
* Devuelve 2 si está en el segundo cuadrante (La coordenada x es negativa y la coordenada y positiva).
* Devuelve 3 si está en el tercer cuadrante (Las coordenadas x e y son negativas ambas).
* Devuelve 4 si está en el cuarto cuadrante (La coordenada x es positiva y la coordenada y negativa).