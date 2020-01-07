# Welcome to the Conflicto Frontera wiki!

# Conflicto en la frontera

El programa consiste en un juego que contiene 12 personajes donde 10 representan a colombianos y los dos restantes a la guardia venezolana, estos personajes se mueven como los caballos en el ajedrez. El movimientos de dichos personajes es aleatorios en una matriz de 8 x 8, luego de 10 movimientos de la guardia se dará el resultado, el cual consiste en cuantos colombianas son capturados y cuantos logran escapar (no capturados).

Para desarrollar el código de este juego (programa) se usa el lenguaje de programación **C++**
 en la IDE CodeBlocks y para su parte grafica posteriormente se usará la biblioteca de programación Allegro.

A continuación se realiza una explicación más detallada del funcionamiento del programa:

- Posicionamiento inicial de los  Colombianos

El posicionamiento se realiza en la matriz de 8 x 8,  pero en nuestro caso el tratamiento de dicha matriz se realiza como un vector de 64 posiciones. Entonces para el posicionamiento de los 10 colombianos, el sistema genera un número aleatorio de 0 a 63 y posiciona uno de los 10 personajes en la casilla correspondiente a este número, esto se repite hasta que están los 10 colombianos estén en 10 posiciones diferentes del vector.

- Posicionamiento de los guardias Venezolanos

Este proceso se realiza de la misma forma que la de los colombianos, el sistema genera un número aleatorio de 0 a 63, si la posición no está ocupada por ningún personaje, el guardia se posicionara en la casilla correspondiente a el número generado, este proceso se realiza dos veces, ya que son dos guardias.

- Movimiento de los Colombianos

El primer paso es escoger que colombiano va a realizar el movimiento, entonces el sistema genera un número aleatorio de 0 a 9 para elegir el colombiano que va a realizar el movimiento, posteriormente el sistema genera un número de 1 a 8 para definir la nueva posición que va a ocupar el personaje y luego se ubica el colombiano en dicha posición, cabe aclarar que la nueva posición no debe estar ocupado por ningún personaje, si esto sucede se pasa al siguiente movimiento y esto se repetirá hasta que la casilla esté disponible.

- Movimiento de los Venezolanos

Este proceso se realiza de la misma forma que el de los colombianos, el sistema genera un número aleatorio que puede ser 1 o 2 para elegir el guardia que va a realizar el movimiento, luego el sistema genera un número aleatorio de 1 a 8 para definir la nueva posición que va a ocupar el personaje y luego se ubica el guardia en dicha posición si esta está disponible, sino es así se pasa a el siguiente movimiento, hasta que encuentre una posición disponible.

Si el personaje no puede realizar ninguno de los 8 movimientos debido a que la nueva posición se encuentre ocupada por el otro guardia o no este dentro de la matriz, se para al siguiente personaje para que pueda realizar la jugada.

En la siguiente imagen se muestran los diferentes movimientos que pueden realizar los 12 personajes del programa:


![Movimientos del caballo (ajedrez).](https://i.imgur.com/yYl2b2L.jpg) 


Figura 1. Movimientos del caballo (ajedrez).

- Captura de los colombianos

Esta acción se da durante la jugada de la guarida venezolana, si durante el nuevo posicionamiento del guarda que va a realizar el movimiento este se da hacia una casilla ocupada por un colombiano, este será capturado, lo que implica que saldrá del tablero de juego hasta que se hayan realizado las 10 jugadas o movimientos por la guardia venezolana.

Luego de estas 10 jugadas se dará el resultado, como se dijo anteriormente el resultado consiste en cuantos colombianos fueron capturados por la guardia y cuantos no, este resultado será mostrado en la interfaz y con esto concluirá el programa.

Nota: El programa solo realizara su ejecución cuando el usuario presione la tecla &quot;flecha arriba&quot; que será la única que estará habilitada. Después de cada jugada se mostrara como quedo el tablero, el número aleatorio original tanto de elección de personaje como de movimiento a realizar.

Para lograr el funcionamiento correcto del juego  se ejecutan las siguientes operaciones o funciones (el siguiente orden no necesariamente es el de ejecución real):

- Escoge las posiciones iniciales
  - Verifica que no se encuentren posiciones repetidas
- Alterna los movimientos entre los colombianos y los venezolanos
  - Escoge el colombiano y la posición a la que debe moverse, también verifica que este no haya sido capturado
  - Reasigna posición, si la escogida está ocupada
- Pasa al siguiente personaje si es seleccionado no pudo realizar el movimiento asignado
- Imprime el tablero para cada movimiento

Los pasos que tiene sentido para el programa son los siguientes:

1. Llenar el tablero aleatorea mente con los 12 caballos e imprimir este tablero
2. Elegir el caballo que se va a mover (dado de 10 y 2 caras)
3. Elegir el movimiento que va a realizar dicho caballo (dado de 8 caras)
4. Realizar el movimiento seleccionado e imprimir nuevamente el tablero
5. Si lo anterior se ejecutó de manera exitosa, se realiza nuevamente 2 con los otros personajes
6. Se repite 3 y posteriormente 4
7. Nuevamente volvemos a 2 y sigue su secuencia hasta 6, hasta que los guardias completen 10 movimientos
8. Se entrega el resultado