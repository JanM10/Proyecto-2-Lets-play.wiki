## BP Game
Se utilizan objetos que la librería nos brinda, como la forma de circulo para la pelota.
La misma librería cuenta con estructuras como vectores, los cuales permiten a los objetos moverse por la ventana
Además el cambio en la dirección de dichos vectores permiten simular los rebotes o también permiten simular la fuerza
y perdida de la misma durante un lanzamiento.
Se usa un sistema de matrices para colocar los obstáculos y los marcos, la razón de esto es para tener un control
más claro de los obstáculos, además de tener una superficie divida en cuadros para aplicar los algoritmos de búsqueda.
La librería de SFML también cuenta con una función llamada "intersecs" que es de getGloalBounds, estas dos funciones permiten
que los objetos reaccionen entre si y esto haga posible la interacción de la pelota con los obstaculos.

## Arreglos
Ambos juegos utilizan arreglos para poder almacenar datos y mostrarlos en pantalla, en el BP Game se utiliza para los colores de la cancha y los obstaculos, en el Puzzle Game para mostrar las imagenes en pantalla.

## Pilas
Una pila puede guardar y regresar sus datos de dos maneras, último en entrar, primero en salir (LIFO) o primero en entrar y el último en salir (FILO). La pila tiene dos operaciones push y pop, y un puntero a la parte superior de la pila. Se utilizan las pilas en el Pathfinding en donde se guardan las posiciones de la ruta correcta.