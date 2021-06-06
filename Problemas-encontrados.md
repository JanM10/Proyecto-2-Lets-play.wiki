En esta parte se detallan los problemas encontrados en el proyecto Let's Play!, y sus respectivas soluciones.

### La pantalla se quedaba fija al iniciar el programa
Cuando se iniciaba el programa, la pantalla de inicio se quedaba constantemente, sin poder hacer click a nada, haciendo que la única manera para poder salir de ella es parando el programa a la fuerza. Se solucionó con otro diseño de pantalla, donde no se ponía la generación o creación de la misma en el ciclo infinito, de esta manera, para poder interactuar con ella.

Otro problema encontrado es la interacción de la pelota con los obstáculos, ya que esta no logra rebotar a no ser que el mouse se encuentre en movimiento dentro de la ventana, ya se intento solucionar de distintas maneras pero no se logra dar con el problema. 

## El balón no rebota contra otros objetos
Cuando se hicieron las físicas del balón, este lograba rebotar contra las paredes, pero cuando intentamos que rebotase contra otro balon o algun otro objeto en pantalla, el balón simplemente lo ignoraba y atravesaba. Luego surgió un problema más raro, el balón si lograba rebotar contra otros objetos pero unicamente si el mouse estaba en movimiento.