# PokéMart Games — Proyecto Web HTML5 y CSS3

Página web informativa y catálogo de videojuegos de la saga **Pokémon** (desde Game Boy hasta Nintendo Switch), desarrollada únicamente con **HTML5** y **CSS3** nativos para el proyecto de la 1ª Evaluación de Lenguaje de Marcas (1º DAM).

## Descripción del sitio web

**PokéMart Games** simula una tienda especializada en entregas clásicas y modernas de Pokémon divididas por generaciones y consolas Nintendo. La web mantiene una estructura semántica común en todas sus páginas (`header`, `nav`, `main` y `footer`) y una paleta de colores inspirada en las clásicas Poké Ball y Master Ball (`#2b2d42`, `#cc0000`, `#ffcc00` y `#f4f6f9`).

### Estructura de archivos

* `index.html`: *Landing page* de bienvenida con presentación de la tienda, resumen por generaciones de consolas, lista de garantías y accesos rápidos al catálogo, destacados y ofertas.
* `contenido.html`: Catálogo principal con **20 videojuegos** en tarjetas flexibles responsivas (`display: flex` con `flex-wrap: wrap`), de los cuales **6 están diferenciados visualmente** (3 destacados y 3 en oferta).
* `destacado.html`: Página de detalle para los juegos destacados por la comunidad (*Pokémon Edición Cristal*, *Pokémon Platino* y *Leyendas Pokémon: Arceus*), con sinopsis, carátulas, tráileres de YouTube embebidos, enlaces a las webs oficiales y tablas técnicas semánticas (`thead`, `tbody`, `tfoot`).
* `oferta.html`: Página de detalle para las ofertas especiales por generación (*Pokémon Esmeralda*, *Pokémon Oro HeartGold* y *Pokémon Escarlata*), también con vídeos, enlaces oficiales y tablas técnicas.
* `contactos.html`: Formulario de atención al entrenador con 4 tipos distintos de `input` (`text`, `email`, `tel`, `number`) más `textarea` y botón `submit`, con validaciones mediante expresiones regulares (`pattern`) e indicadores visuales por color.
* `css/estilo.css`: Hoja de estilos única organizada por secciones y comentada.
* `imagenes/`: Carpeta con el logotipo y las 20 carátulas del catálogo.

## Elementos originales incluidos

* **Doble sección de detalle diferenciada por categoría:** Además de los juegos destacados de la comunidad (`destacado.html`), se ha creado una sección adicional de ofertas por época de consola (`oferta.html`), reuniendo **6 fichas completas** con vídeos y tablas técnicas en lugar de solo 2.
* **Navegación directa por anclas desde el catálogo:** Las tarjetas de *¡Destacado!* y *¡Oferta!* en `contenido.html` enlazan directamente al bloque concreto del juego correspondiente (`destacado.html#cristal`, `oferta.html#esmeralda`, etc.) mediante identificadores de sección.
* **Distintivos visuales flotantes en las tarjetas:** Etiquetas posicionadas de forma absoluta (`¡Destacado!` y `¡Oferta!`) junto con bordes y fondos diferenciados respecto al resto del catálogo.
* **Validación visual en tiempo real tanto individual como del formulario completo:** Uso de pseudo-clases CSS (`:valid`, `:invalid`, `:not(:placeholder-shown)`) para cambiar colores de fondo y borde de cada campo y del contenedor del formulario completo según el estado de validación.
* **Diseño adaptativo y pie de página fijo inferior (*sticky footer*):** Estructura Flexbox en el `body` (`min-height: 100vh`) para mantener el pie de página siempre en la parte inferior y animaciones suaves (`transition` y `transform`) en tarjetas, bloques informativos y botones.
