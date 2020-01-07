# Conflicto en la frontera

A continuación se presentan 4 casos de uso para este juego:

**CASO DE USO N° 1**

**Nombre:** Nombrar los 12 jugadores

**Objetivo:** Colocar les nombre a los 10 colombianos y los 2 venezolanos, para diferenciarlos en la matriz

**Descripción:** El sistema genera una pantalla con el mensaje: Bienvenido a conflicto en la frontera // Ingrese el nombre del colombiano 1; el usuario debe ingresar 12 nombres de los cuales los 10 primeros serán asignados a los colombianos y los dos últimos a los venezolanos.

**Flujo básico**

- El usuario inicia el juego
- El sistema solicita los 12 nombres
- El usuario oprime la tecla &quot;Enter&quot; para continuar
- El sistema válida la información
- El sistema le asigna los nombres a cada uno de los jugadores
- El sistema muestra el menú de inicio del juego
- El sistema espera una nueva instrucción

**Flujo alterno**

- Si el usuario no coloca ningún nombre el juego no iniciara, también si intenta iniciar el menú con alguna tecla  no sucede nada, ya que esta parte solo funciona con el mouse.

**Post Condición**

- El sistema guarda los nombres de los personajes y muestra al usuario el menú

**Requerimiento especial**

- Solo el mouse es válido para continuar con el proceso
- El juego utiliza una interfaz gráfica llamada &quot;allegro&quot; la cual debe ser instalada antes de ejecutar el programa

**CASO DE USO N° 2**

**Nombre:** Posicionamiento inicial de los jugadores

**Objetivo:** Colocar los 10 Colombianos y los 2 venezolanos en 12 diferentes posiciones de la matriz

**Descripción:** El sistema genera un número aleatorio de 0 a 63 y posiciona uno de los 12 personajes en la casilla correspondiente a este número, esto se repite hasta que están los 10 colombianos y los 2 venezolanos estén en 10 posiciones diferentes del vector. También le asigna la imagen representativa a los personajes.

Los sapitos     ![](https://i.imgur.com/lMlD7GX.png) representan a los colombianos y las boinas ![](https://i.imgur.com/9JlTvww.png) la Guardia venezolana.

**Flujo básico**

- El usuario inicia el juego
- El sistema solicita oprimir una tecla para continuar &quot;flecha arriba&quot;
- El usuario oprime la tecla
- El sistema valida la información
- El sistema genera el número aleatorio, posiciona el jugador y repite este proceso 12 veces
- El sistema muestra la matriz con los 12 jugadores y su respectiva imagen que lo representa
- El sistema espera una nueva instrucción

**Flujo alterno**

- Si el usuario oprime una tecla distinta a la solicitada, no sucede nada y el programa sigue esperando que se oprima dicha tecla.

**Post Condición**

- El sistema guarda las posiciones de los personajes y muestra al usuario la interfaz

**Requerimiento especial**

- Solo hay una tecla válida para continuar con el proceso
- El juego utiliza una interfaz gráfica llamada &quot;allegro&quot; la cual debe ser instalada antes de ejecutar el programa

**CASO DE USO N° 3**

**Nombre:** Movimiento de los Colombianos

**Objetivo:** Colocar a uno de los 10 colombianos en una nueva posición de la matriz

**Descripción:** El sistema genera un número aleatorio de 0 a 9 para escoger el colombiano que va a realizar el movimiento, posteriormente el sistema genera otro número aleatorio de 1 a 8 para definir la nueva posición que va a ocupar el personaje y luego se ubica en dicha posición.

** Flujo básico**

- El sistema escoge al colombiano (genera un número de 0 a 9)
- El sistema escoge que movimiento se va a realizar (genera un número de 1 a 8)
- El sistema verifica si el movimiento es válido (la nueva posición esta vacía)

- El sistema coloca el colombiano en su nueva posición
- El sistema imprime la matriz con el colombiano ocupando la nueva posición
- El sistema también imprime el número del colombiano y número del movimiento que fueron seleccionados (números aleatorios)

**Flujo alterno**

- Si el movimiento no es válido (posición ocupada por otro personaje) se  escoge el siguiente movimiento, hasta que alguno pueda ser realizado por este colombiano
- Si el colombiano seleccionado no puede realizar ninguno de los 8 movimientos, se pasa al colombiano siguiente
- El paso anterior se repite hasta que algún colombiano pueda realizar alguno de los 8 movimientos
- Si el usuario oprime una tecla distinta a la solicitada, no sucede nada y el programa sigue esperando que se oprima dicha tecla

**Post Condición**

- El sistema guarda las posiciones de los personajes y espera una nueva instrucción

**Requerimiento especial**

- Solo hay una tecla válida para continuar con el proceso
- El juego utiliza una interfaz gráfica llamada &quot;allegro&quot; la cual debe ser instalada antes de ejecutar el programa

**CASO DE USO N° 4**

**Nombre:** Movimiento de los Venezolanos

**Objetivo:** Colocar a uno de los 2 Venezolanos en una nueva posición de la matriz

**Descripción:** El sistema genera un número aleatorio que puede ser 1 0 2  para elegir el guardia venezolano que va a realizar el movimiento, luego el sistema genera otro número aleatorio de 1 a 8 para definir la nueva posición que va a ocupar el personaje y luego se ubica en dicha posición.

** Flujo básico**

- El sistema escoge al venezolano (genera un número de 1 a 2)
- El sistema escoge que movimiento se va a realizar (genera un número de 1 a 8)
- El sistema verifica si el movimiento es válido (la nueva posición está vacía o es ocupada por un colombiano)

- El sistema coloca el venezolano en su nueva posición
- El sistema imprime la matriz con el venezolano ocupando la nueva posición
- El sistema también imprime el número del venezolano y número del movimiento que fueron seleccionados (números aleatorios)

**Flujo alterno**

- Si el movimiento no es válido (posición ocupada por otro el otro guardia) se  escoge el siguiente movimiento, hasta que alguno pueda ser realizado por este personaje
- Si el venezolano seleccionado no puede realizar ninguno de los 8 movimientos, se pasa al otro guardia
- Ahora con el otro guardia se verifica si se puede hacer el movimiento, sino es así se pasa al siguiente, hasta que pueda realizar uno de los 8 movimientos
- Si el usuario oprime una tecla distinta a la solicitada, no sucede nada y el programa sigue esperando que se oprima dicha tecla

**Post Condición**

- El sistema guarda las posiciones de los personajes y espera una nueva instrucción

**Requerimiento especial**

- Solo hay una tecla válida para continuar con el proceso
- El juego utiliza una interfaz gráfica llamada &quot;allegro&quot; la cual debe ser instalada antes de ejecutar el programa

En la siguiente imagen se muestran los diferentes movimientos que pueden realizar los 12 personajes del programa:

 ![Imgur](https://i.imgur.com/yYl2b2L.jpg)

Figura 1. Movimientos del caballo (ajedrez).

**CASO DE USO N° 5**

**Nombre:** Captura de los colombianos

**Objetivo:** Determinar como un personaje venezolano captura a uno colombiano

**Descripción:** Esta acción se da durante la jugada de la guarida venezolana, si durante el nuevo posicionamiento del guarda que va a realizar el movimiento, este se da hacia una casilla ocupada por un colombiano, el colombiano será capturado, lo que implica que saldrá del tablero de juego hasta que se hayan realizado las 10 jugadas o movimientos por la guardia venezolana.

**Flujo básico**

- El sistema verifica si el la nueva posición a la que se tiene que mover el guardia esta ocupada por un colombiano
- Si el paso anterior es cierto, el sistema remplaza el colombiano por el venezolano
- El sistema imprime la matriz con un colombiano menos
- Luego de 10 jugadas por parte de los venezolanos, el  sistema cuenta cuantos colombianos quedan en la matriz y los almacena en un variable
- El sistema calcula cuantos colombianos fueron capturados, a 10 le resta los que quedan y el resultado son los capturados.
- El sistema imprime la matriz sin los colombianos capturados y la cantidad de ellos que fueron capturados

**Flujo alterno**

- Los guardias en cada juagada capturan un colombiano
- El sistema imprime la matriz sin colombianos y la frase todos los colombianos fueron capturados

**Post Condición**

- El sistema guarda las posiciones de los personajes y espera una nueva instrucción

**Requerimiento especial**

- No recibe ninguna instrucción del usuario
- El juego utiliza una interfaz gráfica llamada &quot;allegro&quot; la cual debe ser instalada antes de ejecutar el programa



Nota: El programa solo realizara su ejecución cuando el usuario presione la tecla &quot;flecha arriba&quot; que será la única que estará habilitada. Después de cada jugada se mostrara como quedo el tablero, el número aleatorio original tanto de elección de personaje como de movimiento a realizar y se terminara luego de 20 movimientos (20 pulsos en la tecla &quot;flecha arriba&quot;). También se requiere que el usuario tenga instalada la librería allegro (para mayor facilidad en este proceso visite el siguiente video: https://www.youtube.com/watch?v=xjQHQzhmOQ8).