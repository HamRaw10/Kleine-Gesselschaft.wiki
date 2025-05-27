# ÍNDICE
### Introducción


### Objetivo del Proyecto


### Alcance
 - 3.1. Alcance Deseable
 - 3.2. Alcance Mínimo


### Temas a Investigar
 - 4.1. Bibliotecas y Frameworks
 - 4.2. Herramientas de Guardado de Información
 - 4.3. Assets para el Proyecto
 - 4.4. Música y Efectos Sonoros


### Descripción de la Propuesta
 - 5.1. Concepto y Trama del Juego
 - 5.2. Vista y Aspecto Gráfico
 - 5.3. Controles del Juego
 - 5.4. Mecánicas de Juego
 - 5.5. Reglas y Objetivos
 - 5.6. Diseño de Niveles y Mapas
 - 5.7. Personajes y Elementos del Juego


### Personajes Jugables


### PNJs


### Criaturas


### Elementos del Juego


### Multijugador
 - 6.1. Descripción General
 - 6.2. Modos de Juego


### Aportes del Proyecto







### introducción
## Objetivo
El objetivo de nuestro videojuego es generar un tipo de videojuego parecido al de mundo gaturro, club penguin, there.com, habbo etc. pero con nuestros propios personajes, mapas, diseños etc. con el fin de que sea en red y masivo, o sea que, al menos 5 a 10 jugadores puedan conectarse a una misma partida y tengan posibilidad de hacerse amigos, interactuar por chat, jugar minijuegos de forma individual o con varios, ver las casas o mapas de cada uno de los personajes etc.
Este proyecto se programara usando la última versión de java y LibGdx para la interfaz gráfica, aplicando todos los conocimientos en POO y redes que hemos adquirido. Nuestro objetivo final es al menos tener un videojuego en red jugable básico y haber desarrollado nuestras habilidades creativas y de programación. 




Videos interesantes para la introducción a los MMO (Massively multiplayer online)
- [I Spent 30 Days in a Dead Game](https://www.youtube.com/watch?v=QSMDb1CWD6Y)
- [Club Penguin Trailer 2008 - YouTube](https://www.youtube.com/watch?v=huoroI9AWFE)
- [Un paseo por Mundo Gaturro (en HD)](https://www.youtube.com/watch?v=6nWDBzOK3mM)

## Alcance
Nuestro proyecto se va a basar en un alcance que incluya  una versión que nos permita jugar en línea con las personas que queramos o que nos sea posible jugar, esto mediante la implementación de las herramientas que vayamos viendo en el transcurso del año

### Alcance Deseable:
Nuestro proyecto pretende incorporar funciones de loguearte con mail, usuario y contraseña, al menos 4 zonas dentro de un mapa, y además la casa de los jugadores que seria otra zona más, o sea que en total serían 5 zonas, que incluyan minijuegos, tiendas e interacción en línea. 
Además pretendemos incluir dentro de las zonas, determinados espacios donde se encuentren comerciantes, y NPCs con misiones que ofrezcan recompensas, y algunos que solo tengan un texto de diálogo, además de incluir herramientas de interacción entre los personajes, que son canje de cosas, desafíos entre los usuarios, diálogos en línea, propuestas de amistades.
Dentro de este juego, los jugadores contarán con dinero, ropa, transportes(que los hagan caminar mas rápido), sombreros, pantalones, zapatos, mascotas y un inventario con objetos que nos permitan realizar acciones de decoración.
Una moderación buena donde se regule, los mensajes de odio, el spam, cuando la inactividad es mayor a 5mins etc.

### Alcance Mínimo:
El alcance mínimo será, que se logueen por usuario y contraseña y al menos que el usuario pueda ver una zona y su propia casa, que pueda interactuar a través de texto en el mapa con otros usuarios que estén alrededor, que pueda comprar items con monedas del juego en alguna de las tiendas como ropa por ejemplo y pueda vestir esa ropa.
El juego también incluirá al menos un minijuego donde uno o más usuarios puedan interactuar al mismo tiempo y mínimo 10 items en el juego con características distintas, por ejemplo zapatos que pueda hacerte correr más rápido.
Una moderación que elimine a los usuarios que su inactividad sea mayor a 5 mins

## Temas a investigar

### Bibliotecas y Frameworks Específicos para Desarrollo de Juegos LibGdx:
 Investigar cómo utilizar el framework LibGdx para desarrollar el juego. Esto incluye entender su arquitectura, las herramientas que proporciona para la creación de gráficos 2D, manejo de eventos y más.


### Herramientas de Guardado de información
Entender cómo guardar información de los usuarios en el juego y que al mismo tiempo otros usuarios puedan acceder a esa información (como la casa del usuario, la ropa que lleva vestida etc.) y que se cree nueva información consecuentemente

### Assets para su Utilización en el Proyecto
**Gráficos y Sprites:** Investigar recursos y técnicas para crear o adquirir sprites y tiles que se adapten al estilo visual del juego. al mismo tiempo desarrollar nuestro propio estilo del juego
Animaciones: Aprender a crear y gestionar animaciones de personajes y elementos dentro del juego.


### Música y Efectos Sonoros
**Bancos de Sonido:** Identificar recursos donde se puedan obtener música y efectos sonoros libres de derechos o con las licencias adecuadas.
**Integración de Sonido en LibGdx:** Investigar cómo incorporar y manejar música y efectos sonoros dentro del juego usando LibGdx.
Si es posible, tal vez alguna banda sonora propia.	




## Descripción de la propuesta
### Concepto y Trama del Juego
El juego se va a llamar “kleine Gesellschaft” y el mismo va a consistir en un mundo abierto donde el personaje pueda interactuar libremente con quienes quiera(que sean jugadores), y realice acciones dentro del juego, ya sea comprar, jugar minijuegos, hacer intercambios, chatear, etc. El mismo además va a poseer monedas, con las cuales va a comprar objetos, mascotas, o también para obtener de las monedas, debería vender objetos de su posesión o jugar determinados minijuegos, y además va a poder realizar si quiere, determinadas misiones con las que va a obtener determinadas recompensas.


### Vista y Aspecto Gráfico
"Kleine Gesellschaft" se presentará con una vista frontal, similar a la presentada en “Club Penguin”, o “mundo gaturro” . Los jugadores podrán ver el entorno desde arriba, lo que les permitirá tener una visión completa y clara del área circundante. Los gráficos serán en 2D, con un estilo de dibujo a mano propio que combine con su entorno. Este estilo propio nos permitirá ver el juego con mayor claridad y de una forma más entretenida.



### Controles del Juego
 **Movimiento:** Para mover al personaje, se deberá clickear en el espacio donde se encuentre, se debe clickear hacia donde el personaje quiera dirigirse, y ahí es donde se moverá.
Interacción: El mouse se utiliza, además, para interactuar con objetos y personajes en el juego. Haciendo clic izquierdo en los personajes hablar con los NPCs, además de que también se podrá interactuar con los otros jugadores y agarrar objetos..
**Inventario:** vamos a tener en la esquina superior derecha, un botón para acceder al mismo.
**Mapa:** El mapa lo va a  tener el usuario en la esquina inferior derecha, el cual lo va abrir clickeando con el mouse .
**Emoticones:** El usuario va a acceder a los mismos, clickeando en la esquina inferior izquierda, y ahí va a tener un inventario de emotes, que al clickear alguno, el personaje lo va a realizar.

### Mecánicas de Juego
**Exploración:** El jugador puede recorrer la parte que quiera en el espacio que el mapa permita
**Comunicación:** Los usuarios van a poder comunicarse mediante un chat en vivo, con mensajes individuales por cada personaje(situado en la parte superior del mismo).
**Multijugador:** Los jugadores pueden interactuar, retarse en minijuegos o canjearse elementos con otros jugadores en línea.

### Reglas y Objetivos
**Las reglas del juego, son las siguientes:**
- No insultarse en el chat
- No ser grosero
- No ser inactivo(Se desconectará después de los 10 minutos de inactividad)
- No hacer spam
- Respetarse entre los jugadores
- Registrarse utilizando un correo electrónico y una contraseña de más de 5 caracteres
- El objetivo del juego, es crear una comunidad que busque personas que quieran buscar amistades nuevas y sanas, por eso se debe respetar a los jugadores de la misma.

### Diseño de Niveles y Mapas
**El valle está dividido en varias zonas, cada una con sus propios recursos, desafíos y secretos:**
-Bosque Frondoso: Abundante en madera y fauna, pero también hogar de criaturas salvajes.
-Montañas Rocosas: Fuente de piedra y metal, pero difícil de escalar y con clima extremo.
-Río y Lago: Proporciona agua y peces, pero también esconde criaturas acuáticas peligrosas.
-Ruinas Antiguas: Llenas de tecnología antigua y secretos, pero vigiladas por guardianes y trampas.

### Personajes y Elementos del Juego
  **Personajes**
Personajes Jugables: Los jugadores pueden personalizar sus avatares, eligiendo entre diferentes apariencias.

 **Diseño, personalizacion y inventario pensado para el juego.**
La idea es usar un estilo “chibi” personalizable para que los usuarios puedan personalizarlo a su gusto.




 ## PNJs (Personajes No Jugables)
**Personajes específicos de la zona:** podrías interactuar con ellos y darte datos específicos o mensajes
Personajes que te asignen una misión.
etc.



## Criaturas
**Animales Domésticos:** Pueden ser domesticados y utilizados para obtener items nuevos

## Elementos del Juego
Ropa propia de los usuarios
Itemas para decorar sus hogares propios
Bailes y otras cosas que puedan usar.






## Multijugador
### Descripción General
La funcionalidad multijugador en "Klein Gesellschaft" permitirá a los jugadores conectarse y jugar juntos en tiempo real a través de una red, y además va a permitir que interactúen entre sí, ya sea comunicándose mediante un chat, retandose en minijuegos, o realizando canjes por elementos suyos.
### Modos de Juego:
En línea:  Los jugadores pueden interactuar entre sí, ya sea comunicándose mediante un chat, retándose a minijuegos o realizando canjes por elementos suyos.

## Aportes 
El desarrollo del proyecto "Klein Gesellschaft" tendrá como un aporte de mayor hacia los videojuegos del género mmo, ya que los mismos se encuentran muy poco jugados en los últimos tiempos, digamos que ofrecería mayor variedad en el mercado de los mismos, además, a diferencia de los otros títulos, como “Club Penguin”, o “Mundo Gaturro”, este juego a diferencia de los ya mencionados contará con:

### Jugabilidad 100% gratuita: 
El mismo no contará con una subscripción para elementos pagos y con prioridad, sino que es gratuito y nadie tiene prioridad sobre el otro.

