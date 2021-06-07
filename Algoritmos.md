## Backtracking
El Backtracking es una técnica de programación para hacer búsqueda sistemática a través de todas las configuraciones posibles dentro de un espacio de búsqueda. En Let's Play!, este algoritmo es utilizado para el juego BPGame, donde la máquina adquiere este algoritmo para encontrar el camino más corto desde donde está la bola y donde se requiere llegar, en este caso, la cancha del jugador.

       bool Backtracking::espacioValido(int matriz[11][21], int Xini, int Yini, int Xfin, int Yfin)
       {
	//Si Xini y Yini no estan dentro de la matriz regresa falso
	if (Xini >= 0 && Xini < 11 && Yini >= 0 && Yini < 21 && //X y Y inicial estan dentro de la matriz
		Xfin >= 0 && Xfin < 11 && Yfin >= 0 && Yfin < 21 && //X y Y final estan dentro de la matriz
		matriz[Xini][Yini] == 0 && matriz[Xfin][Yfin] == 0)//El sapcio dentro de la matriz nom esta bloqueado
	{
		//cout << "Si cumple" << endl;
		return true;
	}
	else {
		//cout << "No cumple" << endl;
		return false;
	     }
    }

## Pathfinding A*
El algoritmo de pathfinding, es un algoritmo de busqueda que encuentra el camino más corto entre dos puntos. El algoritmo A* utilizauna formula para calcular la ruta mas corta, dicha formula es la siguente: F = G + H. Donde la G representa el coste de movimiento para desplazarse desde el punto de partida hasta una casilla casilla de la cuadrícula. Luego la H representa el coste estimado para desplazarse desde una casilla determinada de la cuadrícula hasta el destino final (heurística). A* mantiene dos estructuras de datos auxiliares, una lista abiertos, en la cual van los nodos que se van a visitar o que se esta visitando en el momento y una lista cerrada para los nodos que ya se visitaron. 

    //Revisa si el numero de celda se encuentra dentro de los parametros de la matriz
    bool Pathfinding::isValid(int matriz[11][21], const Pair& point)
    {	// Returns true if row number and column number is in range
	//Retorna verdadero si el numero de la fila y la columna esta dentro del rango
	if (11 > 0 && 21 > 0)
		return (point.first >= 0) && (point.first < 11) && (point.second >= 0) && (point.second < 21);
	return false;
    }