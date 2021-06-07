En esta parte se detallan los problemas encontrados en el proyecto Let's Play!, y sus respectivas soluciones.

### La pantalla se quedaba fija al iniciar el programa
Cuando se iniciaba el programa, la pantalla de inicio se quedaba constantemente, sin poder hacer click a nada, haciendo que la única manera para poder salir de ella es parando el programa a la fuerza. Se solucionó con otro diseño de pantalla, donde no se ponía la generación o creación de la misma en el ciclo infinito, de esta manera, para poder interactuar con ella.

Otro problema encontrado es la interacción de la pelota con los obstáculos, ya que esta no logra rebotar a no ser que el mouse se encuentre en movimiento dentro de la ventana, ya se intento solucionar de distintas maneras pero no se logra dar con el problema. 

### El balón no rebota contra otros objetos
Cuando se hicieron las físicas del balón, este lograba rebotar contra las paredes, pero cuando intentamos que rebotase contra otro balón o algún otro objeto en pantalla, el balón simplemente lo ignoraba y atravesaba. Luego surgió un problema más raro, el balón si lograba rebotar contra otros objetos pero únicamente si el mouse estaba en movimiento.

### En el puzzle, las imágenes no se acoplaban bien
Al cargar las imagen en el puzzle, esta se colocaba bien en una matriz de 4x4, pero al colocarla en otra de otro tamaño, no se colocaba bien. Se arregló con simplemente cambiar el tamaño de la matriz donde se clickea para mover las piezas del puzzle, de este modo para que se acomode correctamente con sus dimensiones.

### Se activa varias veces el pathfinding y el backtracking
Aveces cuando se hace un tiro, tanto el pathfinding como el backtracking siguen calculado la ruta cuando no deberia, ya que la ruta unicamente se deberia calcular cuando la velocidad es igual o menor a 0, lo que significa que cuando el balon se encuentra en movimiento no se deberia calcular la ruta.