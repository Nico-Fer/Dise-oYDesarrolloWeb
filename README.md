# Mi coleccion de videojuegos - Galeria Visual

Repositorio para los trabajos practicos de la materia Optativa "Diseño y Desarrollo Web" de UADE.

## Datos del alumno

Nombre y apellido: Nicolas Fernandez

## Titulo de la galeria

"Mi coleccion de videojuegos"

Sitio publicado: https://nico-fer.github.io/Dise-oYDesarrolloWeb/

## Tema elegido

Videojuegos. Mas puntualmente, la coleccion personal de juegos que fui juntando con los años,
tanto fisicos como digitales, de distintas consolas.

## Descripcion de la propuesta

La galeria muestra las cajas de los juegos de mi coleccion, fotografiadas una por una. Cada juego
tiene su propia pagina con la foto de adelante y de atras, algunos datos basicos (consola, año,
genero y desarrollador) y un comentario corto mio contando por que lo tengo o como lo jugue.
Los juegos estan agrupados por consola para que sea mas facil de recorrer.

## Objetivo

El objetivo es mostrar de una forma ordenada y visual una coleccion que hoy esta guardada en una
caja y en varias cuentas digitales, y que ademas sirva como un pequeño registro personal de los
juegos que me marcaron. Tambien me sirve para practicar HTML y CSS a lo largo de la cursada.

## Contenidos

- 11 juegos de la coleccion, cada uno con su propia pagina.
- Fotos de la caja de cada juego, de frente y de atras.
- Ficha con la consola, el año, el genero y el desarrollador.
- Un comentario personal en cada juego.
- Pagina de inicio con los juegos agrupados por consola (PS4, PS5, Nintendo DS y Nintendo Switch).
- Barra de navegacion en todas las paginas para ir a cualquier juego o volver al inicio.

## Decisiones de diseño

Colores:

- Fondo general gris oscuro (#1b1b26) y cajas un poco mas claras (#262635).
- Violeta (#7b5cff) para los titulos, los bordes y el boton de volver.
- Celeste (#59c2ff) para los enlaces.
- Texto en blanco roto (#e8e8e8) y gris claro (#b5b5c5) para los datos secundarios.

Tipografias:

- Trebuchet MS para los titulos.
- Verdana para los textos, con Arial como alternativa.

Por que:

Elegi el fondo oscuro porque es como se ven casi todos los menus de las consolas y ademas hace que
resalten las fotos de las cajas, que son bastante coloridas. El violeta y el celeste los saque de
los colores que usan las consolas en sus interfaces. Las tipografias son simples y sin adornos para
que se lea facil y para que la atencion quede en las imagenes.

Maquetacion:

- Las tarjetas de la galeria estan armadas con CSS Grid (4 columnas en pantallas grandes).
- La barra de navegacion y la ficha de cada juego usan Flexbox.
- Los tamaños estan puestos en rem y en porcentajes para que se adapten.

Responsive:

- Hay dos media queries: una en 900px, donde la galeria pasa a 2 columnas, y otra en 600px, donde
  queda en 1 sola columna, la navegacion se achica y las fotos de la ficha se ponen una abajo de la otra.

## Estructura del sitio

- index.html: presentacion de la galeria y las tarjetas de cada juego separadas por consola.
- Una pagina HTML por cada juego (bloodborne.html, spiderman.html, etc).
- css/style.css: hoja de estilos usada por todas las paginas.
- img/: fotos de las cajas de los juegos (frente y dorso).
