# Propuesta del proyecto TejoManía

## Introducción
### Objetivo
El objetivo del trabajo es desarrollar un videojuego en red sobre tejo / hockey de aire en 2D para PC, siendo programado en Java con la integración y uso del framework LibGDX en su versión 1.13.1.

El mismo está inspirado en videojuegos ya existentes sobre el tejo / hockey de aire.

A modo de ejemplo, existe el siguiente juego:

![image](https://github.com/user-attachments/assets/338f0566-0257-433c-913a-137820728e0f)

Video con gameplay de Glow Hockey 2: https://www.youtube.com/watch?v=2sh8rshmLig

### Alcance
El alcance del proyecto “TejoManía” involucra desarrollar y crear el juego con las tecnologías mencionadas, con versiones de a 1 o 2 jugadores por partida, incluyendo multijugador por redes. El alcance se define por lo siguiente:


#### Alcance deseado
Se desea tener un modo libre en donde el jugador pueda enfrentarse a una computadora de distintos niveles o a otros jugadores, ya sea en la misma computadora o en línea, además de poder elegir a cuántos minutos y/o a cuántos puntos lo quiere jugar. Antes de iniciar la partida, el / los jugadores elegirán su nombre. Podrían haber hasta cinco canchas para elegir, también.

Otros objetivos incluyen:
- Power-ups / Modificadores y tiros especiales:
- - Los power-ups / modificadores incluirían congelar al jugador rival por cierta cantidad de segundos, dividir el disco en dos o más, gol doble, controles invertidos, entre otros.
- - El tiro especial estaría relacionado a una barra especial la cual se va llenando mientras más tiros haga el jugador. Al llenarse, el jugador podrá realizar un tiro especial, lo cual vaciará la barra. Pueden haber dos tiros especiales: Desaparecer el disco hasta que entre al arco rival o que el rival entre en contacto con el disco - Tiro potente en cierta dirección
- Modo historia, en donde el jugador irá enfrentando a distintos rivales únicos de cada vez mayor dificultad.
- Modo torneo, en donde el jugador podría jugar una fase eliminatorias desde octavos de final, simulando un Mundial de selecciones.
- Modo liga, en donde se enfrentan 10 países en un formato de liga todos contra todos.
- Sistema de logros por conseguir ciertas cosas, como usar un tiro especial por primera vez, ganar por goleada, atajar un tiro invisible, etc.
- Obstáculos, dificultando el paso de los jugadores y el disco durante la partida.
- Guardar los resultados de ciertas partidas si el jugador así lo desea.
- Un modo oscuro absoluto para partidas de 1 jugador o en redes multijugador, donde sólo se podría ver lo que ocurre en cancha propia.
- Efectos de sonido y canciones de fondo.

#### Alcance mínimo
* Modo de juego libre:
* - Contra la computadora (modo 1 jugador)
* - Contra otro jugador (modo 2 jugadores o multijugador en redes)
* - Con la opción de jugar con o sin power-ups / modificadores ni tiros especiales
* - Pudiendo elegir nombres, el tiempo, los puntos a jugar y la dificultad de la computadora.
* Modo torneo.
* Modo liga.
* Habrá un menú de pausa.
* Debe haber como mínimo tres canchas disponibles para jugar los partidos.
* - Las mismas mostrarán los nombres, el tiempo y el puntaje. Las últimas dos dependerán de si han sido seleccionadas o no.
* Estarán disponibles al menos tres power-ups / modificadores de los ya mencionados en el alcance deseable, y los dos tiros especiales mencionados.
* Incluir efectos de sonido.


## Descripción de la propuesta

### Apartado de investigación y desarrollo
Para poder desarrollar el juego, se investigarán los siguientes ítems:
- Framework LibGDX
- Box2D para posibles aplicaciones de física
- Assets, ver si serán necesarios en caso de hacerse el modo historia.

### Apartado de diseño del juego (game design)
#### Concepto del Juego
El juego trata sobre el tejo de aire, en donde dos jugadores utilizan un mazo para golpear un disco y embocar en el arco rival. El partido puede terminar por un máximo de puntos o por tiempo límite, opcional para cada jugador.

#### Vista y Aspecto Gráfico
Durante la partida, se verá la cancha elegida, los mazos de los jugadores, un disco e indicadores como los nombres, el tiempo restante, la cantidad de goles hechos por ambos bandos y la barra especial de ambos jugadores, en una estructura similar a un juego como el PONG, o, para la temática de este juego en particular, el Glow Hockey 2. Todo en gráficos 2D.

#### Controles del Juego:
* **Movimiento**: Las teclas de flechas (↑, ↓, ←, →) o las teclas W, A, S, D para mover a los mazos en las cuatro direcciones.
* **Menú de pausa**: Presionando la letra ESC, el jugador podrá acceder al menú de pausa, permitiendo acceder a opciones de configuración, entre otras.
* **Tiro especial**: El tiro especial se activa con la tecla X (jugando con WASD) o con la tecla M (jugando con las flechas).

#### Elementos del Juego

**Power-ups / Modificadores**: Los power-up serán habilidades especiales que se podrán adquirir mediante el transcurso del partido, que se activarán al momento que el disco entre en contacto con ellos. Los modificadores funcionan de forma similar, aunque no son necesariamente beneficiosos para el jugador que los activa.

**Tiro especial**: Tiro que puede realizar un jugador tras llenar su barra especial (tras realizar suficientes tiros).

**Obstáculo**: Si el jugador desea, en la cancha habrán obstáculos haciendo que el partido se vuelva más impredecible.

**Un jugador**: Los jugadores pueden enfrentarse a un CPU de distintos niveles.

**Dos jugadores**: Los jugadores podrán enfrentarse entre sí mediante la misma computadora.

**Multijugador**: Los jugadores pueden competir con otros jugadores en línea.

**Modo historia**: En este modo podrás enfrentarte a distintos jugadores escalando su dificultad a través de vencerlos en un partido. Cada personaje tendrá su diseño, breve descripción, habilidades y debilidades. No podrás avanzar de jugador hasta vencerlo.

**Modo torneo**: El jugador deberá elegir un país de los 16 disponibles, y jugará una fase eliminatoria desde octavos de final. El jugador deberá elegir las reglas del torneo antes de empezar a jugarlo, dificultad, tiempo, etc. 

**Modo liga**: El jugador deberá elegir un país de los 10 disponibles, jugará contra cada uno de esos países, y habrá una tabla de posiciones para ver quien es el campeón al terminar todas las fechas. Podrá ser solo ida (9 fechas) o ida y vuelta (18 fechas). El jugador deberá elegir las reglas del torneo antes de empezar a jugarlo, dificultad, tiempo, etc. 

**Sistema de logros**: Este sistema guarda los logros de los jugadores y tendrá una ventana única para guardarlos. Ejemplos de logros: "Rey de los rebotes": Hacer 3 rebotes antes de anotar. “Valla invicta”: Ganar sin que te anoten ningún punto. “Goleada”: Ganar por 3+ goles.

**Ingreso de nombre**: Cada jugador deberá ingresar su nombre antes de comenzar el partido.

**Diseño de canchas**: Cada cancha tendrá un diseño único. Mínimo el jugador va a tener 3 opciones de cancha diferentes para elegir. Algunas ideas de canchas son: Hielo (azul), césped (verde) o tierra (marrón).

## Aportes

Aunque este juego se basa en videojuegos ya existentes sobre tejo / hockey de aire, se diferencia del resto gracias al uso de modificadores y power-ups. Además de sus diferentes modos de juegos ya mencionados.

En caso de cumplirse con lo estipulado en el alcance deseable, el modo historia, los obstáculos y los logros también serían aportes notables en comparación al resto de juegos de tejo.


## Decisiones de diseño

Se decidió por hacer una diseño de la cancha básico, con el fondo blanco, dos areas y una linea marcando la mitad de la cancha, como una de las distintas canchas que el usuario podrá elegir más adelante.


## Explicación de las mecánicas implementadas

**Movimiento**: Los jugadores cuando juegan contra la CPU y multijugador podrán moverse con el teclado(A, W, D, S). Cuando juegan en el modo 2 jugadores el de la izquierda se moverá con el teclado y el de la derecha con las flechas.

**Punto**: El jugador anotará un punto cuando la pelota ingrese al area del oponente.

**Tiro especial**: Cuando se llene la barra de abajo, el jugador dispondrá de un tiro especial, cuando suceda esto, el mazo del jugador se pondrá más brillante.

**Barrera**: El jugador no podrá pasar con el mazo más allá de su lado de la cancha.


## Informe de Desafíos: Una página o sección dedicada a los desafíos encontrados y cómo se solucionaron.

Un desafio fue el de diseñar la cancha, ya que no nos poniamos de acuerdo en su elección, entonces decidimos hacerla lo más simple posible para poder seguir con la lógica del juego.

Otro desafio fue el de las colisiones, ya que al principio no funcionaba bien y y el disco colisionaba antes de chocar con la pared. Teniamos el problema de que cálculo de colisiones usaba  posicionX/posicionY como si fueran el centro, pero era la esquina superior izquierda. Hasta que nos dimos cuenta y corregimos usando siempre el centro del disco para las colisiones, y que posicionX/posicionY representen el centro, no la esquina. 