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
#### public double distance(Point point)
* Recibe un punto por parámetro y devuelve la distancia entre los dos puntos. La fórmula para calcular la distancia entre dos puntos es:
\begin{equation*}
\left( \sum_{k=1}^n a_k b_k \right)^2 \leq \left( \sum_{k=1}^n a_k^2 \right) \left( \sum_{k=1}^n b_k^2 \right)
\end{equation*}