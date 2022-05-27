# OBJETIVO:

El objetivo del trabajo era programar un juego de preguntas (yincana) en el que se establecían tres puertas (una por pregunta) que había que atravesar. 
Cada vez que se consiguiese atravesar una "puerta" se obtendría una recompensa, en función de las habilidades mostradas por el jugador. Sus habilidades se medirían en función de su rapidez y de su acierto. 
Para el diseño de la aplicación se ha seguido el siguiente ![Diagrama de flujo.](https://github.com/aigora/twQ103_2122-puertergeist/blob/master/diagrama_de_flujo.png)

# TUTORIAL:

Según iniciamos el programa nos encontramos con el título del juego así como con una cita del autor Gregory Maguire para ambientar el juego y preparar al jugador para lo que se le avecina.

![](https://github.com/aigora/twQ103_2122-puertergeist/blob/master/Images/banner.png?raw=true)

En la siguiente pantalla aparecen unas breves instrucciones del juego y los modos de juego.

![](https://github.com/aigora/twQ103_2122-puertergeist/blob/master/Images/instrucciones.png?raw=true)

En el menú disponemos de 4 opciones: 1 jugador, 2 jugadores, mejores puntuaciones y salir del juego.

![](https://github.com/aigora/twQ103_2122-puertergeist/blob/master/Images/menu.png?raw=true)

Una vez seleccionamos la opción de un jugador la consola nos pide el nombre del mismo.

![](https://github.com/aigora/twQ103_2122-puertergeist/blob/master/Images/nombre%20del%20jugador.png?raw=true)

Ahora accedemos a la zona de puertas, donde nos dan a elegir la dificultad, debemos elegir entre fácil y difícil, cada vez que avancemos contestando bien , de nuevo el juego nos dará a elegir la dificultad de la siguiente pregunta.

![](https://github.com/aigora/twQ103_2122-puertergeist/blob/master/Images/puertas.png?raw=true)

Aquí tenemos un ejemplo de pregunta, como se puede ver si fallas te deja seguir contestando hasta que se acierte y se pase a la siguiente pregunta, aunque esto se ve afectado en la puntuación final.

![](https://github.com/aigora/twQ103_2122-puertergeist/blob/master/Images/ejemplo%20de%20pregunta.png?raw=true)

Tras tres rondas de preguntas el programa te da la puntuación final y el tiempo empleado para contestar las preguntas.

![](https://github.com/aigora/twQ103_2122-puertergeist/blob/master/Images/puntuacion.png?raw=true)

Si a la hora de jugar decidimos jugar con dos jugadores, el programa nos pedirá dos nombres distintos.

![](https://github.com/aigora/twQ103_2122-puertergeist/blob/master/Images/2%20jugadores.png?raw=true)

El juego será exactamente igual con 3 rondas para cada uno, en las que se podrá elegir entre fácil y difícil en cada pregunta.

En la opción de tabla de mejores puntuaciones lo que el juego nos mostrará será los 10 mejores resultados de las partidas jugadas, tanto en solitario como en 1vs1

![](https://github.com/aigora/twQ103_2122-puertergeist/blob/master/Images/tabla%20de%20puntuaciones.png?raw=true)


# FUNCIONES Y FICHEROS:

## FUNCIONES:
El menú inicial está compuesto de un switch-case con 4 opciones. Si no se elige la opcion Salir, el menú se muestra una y otra vez utilizándose para ello un do-while.

Hay 3 estructuras principales que son: Pregunta, Jugador y Puntuaciones.

Las funciones principales son:
```
int Banner(void);
```
Esta función dibuja el logo del programa y muestra las instrucciones.

```
struct Pregunta LeerPreguntaCSV(int dificultad);
```
La función LeerPreguntaCSV es la encargada de leer una pregunta aleatoria de una dificultad seleccionada del fichero preguntas.txt. Para ello utiliza dos funciones auxiliares:
ContadorLineas y LeerPregunta. ContadorLineas cuenta el número de líneas del fichero preguntas.txt. Solo lee las lineas que comienzan por # (preguntas fáciles) o por $ (preguntas difíciles).
Las líneas que empiezan por & no las considera. En el fichero preguntas.txt la línea que está al final solo contiene un &, se encuentra ahí para asegurarse que la penúltima línea tiene un retorno de carro.
La función LeerPregunta se sitúa en la línea que le indican y lee y asigna la pregunta, las respuestas y la respuesta correcta, así como el número de pregunta solicitada.
La función LeerPreguntaCSV genera un número aleatorio entre 1 y el número de líneas (fáciles o difíciles), y luego pide que se lea la pregunta que hay en esa línea correspondiente al número aleatorio usando la función LeerPregunta.

```
int EscribirPuntuacionJugadoresCSV(struct Jugador jug[2], int num_jugadores);
```
La función EscribirPuntuacionJugadoresCSV se encarga de recoger la puntuación conseguida por cada jugador. Para ello abre el fichero de puntuaciones, en modo escritura, posicionándose al final del archivo, y guarda las mismas teniendo en cuenta si la partida ha sido individual o multijugador. 

```
struct Puntuaciones LeerPuntuacionJugadoresCSV(int num_jugadores);
```
Esta función utiliza los datos almacenados en el fichero de puntuaciones. Y es utilizada por la función LeerEstadisticas.
```
int ComenzarJuego(int num_jugadores);
```
La función ComenzarJuego arranca la partida. Pide el nombre al jugador/es. Va preguntando qué nivel de pregunta elegimos y nos la muestra en pantalla. Si fallamos la respuesta, nos informa y se vuelve a mostrar la pregunta (usando un bucle do-while), y va contando los intentos que utiliza el jugador para conseguir la respuesta correcta.
También va registrando el tiempo empleado. Al final de la partida muestra en pantalla las puntuaciones conseguidas. Y si es partida multijugador nos indica quién de los dos ha ganado. Para la parte principal se ha utilizado un doble bucle 'for' ejecutando el mismo código para las 3 preguntas y los 2 jugadores.
 
```
int LeerEstadisticas(void);
```
Esta función nos sirve para mostrar las mejores puntuaciones. Primero nos muestra las de las partidas individuales, cuenta un tiempo (temporizador de 15 segundos) indicado y posteriormente muestra los mejores tiempos de las partidas multijugador. 

## FICHEROS:

Hemos utilizado dos ficheros: uno de puntuaciones, que almacena las puntuaciones de los jugadores; y otro para las preguntas, que contiene las preguntas que se lanzan al jugador discriminadas en fáciles y difíciles.

El fichero de puntuaciones se crea solo si no existe. El fichero de preguntas utiliza un formato CSV separado por ';' y el fichero de puntuaciones utiliza un formato de CSV separado por espacios.







