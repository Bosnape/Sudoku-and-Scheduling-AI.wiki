## Problema seleccionado: Sudoku

Para el problema de un agente de busqueda, elegimos desarrollar un agente que resuelva un Sudoku proporcionado, de forma eficiente. Aunque el problema es relativamente sencillo, hay que tener en cuenta que el numero de estados posibles es muy grande, por lo que se requiere de una gran cantidad de búsqueda y de estrategias para resolverlo de manera eficiente.

## Justificación del algoritmo de búsqueda

A continuacion, compararemos dos algoritmos de búsqueda en terminos de sus caracteristicas: A* Search y Greedy Best-First Search.

| Caracteristica | A* Search | Greedy Best-First Search |
| ------------ | :-------: | :----------------------: |
| Completitud | Si | No |
| Optimalidad | Si | No |
| Complejidad en memoria | O(b^d) | O(b^d) |
| Complejidad temporal | O(b^d) | O(b^d) |

> Nota: 'b' es el factor de ramificacion (el maximo numero de sucesores para cualquier estado dado) y 'd' es la profundidad de la solucion (el numero de acciones necesarias para llegar a la meta desde el estado inicial).

Usaremos el algoritmo de A* Search para resolver el problema de Sudoku, ya que es un algoritmo que es tanto completo como optimo (si el costo de la heuristica es admisible y consistente).

## Definicion del espacio de estados

El juego de Sudoku es un juego de logica que consiste en llenar un tablero de 9x9 con numeros del 1 al 9, de manera que cada fila, columna y region (3x3) contenga todos los numeros del 1 al 9.
Asi, considerando esto, el espacio de estados es el conjunto de todas las configuraciones posibles de un tablero 9x9 a partir de un tablero inicial; siempre y cuando se cumplan las reglas del juego.

- States (estados): Matrices de 9x9 con numeros del 0 al 9, donde el 0 indica una celda vacia.
- Actions (acciones): Por razones de eficiencia tanto en tiempo como en memoria, la función actions(s) no devolverá todas las posibles acciones (colocar números del 1 al 9 en celdas vacías) que se pueden tomar en un estado n. En su lugar, implementamos la heurística Minimum Remaining Values (MRV), donde la función devolverá únicamente los valores válidos que se pueden colocar en la celda que tiene menos opciones disponibles. De esta manera, la función actions(s) identificará la "mejor" celda y sus posibles valores, lo que reduce mucho el tamaño de la cola de prioridad y hace mas rapida la búsqueda hacia el estado objetivo.
- Result (modelo de transicion): Nueva matriz 9x9 que resulta de llenar una celda vacia con un numero del 1 al 9.
- Action cost (costo): 1. Llenar cada celda tiene un costo de 1.

Ejemplo de espacio de estados:

![Espacio de estados](https://github.com/user-attachments/assets/c664372d-debc-4b0f-9186-e36e441ec72a)

En la imagen se puede ver un ejemplo de un tablero de Sudoku (estado inicial), un estado con una celda llena (estado intermedio) y un estado final (meta). El espacio de estados mostrado es muy reducido, debido a que hay demasiados estados posibles que pueden ser alcanzados desde el estado inicial. Por lo que, en la imagen, las areas grises de arriba y abajo representan el espacio de estados total que no se muestra.

## Diseño de la heuristica

Una heuristica es una funcion que estima el costo de llegar a la meta desde un estado. En el ejercicio de Sudoku el costo puede ser el numero de celdas vacias, la sumatoria de opciones posibles para cada celda vacia, entre otras. Asi pues, se tiene que:

1. h1(n) = numero de celdas vacias en el estado n.
2. h2(n) = sumatoria de opciones posibles para cada celda vacia en el estado n.

La primera opcion es la mas simple y la mas rapida de calcular, pero no es la mas precisa. Por otro lado, la segunda opcion es la mas precisa, pero a su vez es mas lenta de calcular.

Por ende, usaremos la primera opcion h1(n).

### Admisibilidad

Una heurística es admisible si nunca sobreestima el costo real mínimo desde el estado actual hasta la meta. En este caso, el costo real mínimo para llegar a la meta es al menos el número de celdas vacías, debido a que cada celda vacía debe ser llenada con un número del 1 al 9. Asi pues, si faltan h1(n) celdas vacias, el costo real es mayor o igual a h1(n).

Por ende, h1(n) es admisible.

### Consistencia

Una heurística es consistente si el costo estimado para llegar a la meta desde un estado n es menor o igual al costo estimado para llegar a la meta desde un estado n' mas el costo real de llegar desde n a n'. Es decir, h(n) ≤ c(n, a, n') + h(n').

Supongamos que n' es un estado generado a partir de un estado n despues de llenar una celda vacia. Entonces, se tiene que h1(n') = h1(n) - 1. Asi pues, 

> h1(n) ≤ c(n, a, n') + h1(n')  
> h1(n) ≤ 1 + h1(n'), donde c(n, a, n') = 1  
> h1(n) ≤ 1 + (h1(n) - 1)  
> h1(n) ≤ h1(n)

Por ende, h1(n) es consistente.

## Analisis y Conclusiones

En el desarrollo del agente de búsqueda para la solución del sudoku pudimos ver como una correcta definición del espacio de estados y acciones hacen que un algoritmo tan general como lo es A* Search sea aplicable para diversos problemas. Si a un humano se le dan las tareas de encontrar la ruta mas corta entre dos lugares y resolver un sudoku, lo normal es que este plantee un paso a paso de su solución muy diferente en ambos casos. Pero al hacer este ejercicio, pudimos ver que con la correcta definición y buen planteamiento del problema, un agente de búsqueda puede resolver con facilidad una gran variedad de problemas.

En nuestro caso, la elección de un algoritmo de búsqueda informada fue muy útil, ya que nos permitió abordar el problema con mayor eficacia y creatividad, evitando recurrir a la fuerza bruta como única alternativa. Al darle al agente un entendimiento del problema a través de la heurística, este pudo desempeñarse satisfactoriamente al tomar "atajos" pasando solo por los nodos que parecieran mas convenientes para llegar a la solución más rápido.

Por otro lado, los resultados que obtuvimos al aplicar las diferentes heurísticas fueron muy interesantes, y nos permitieron ver lo importante que es darle al agente información de valor de manera que este tenga un entendimiento real del conjunto de estados.

