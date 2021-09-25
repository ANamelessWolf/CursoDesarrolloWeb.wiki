# Manejo de Imágenes

En esta sección se verá como insertar imágenes. Para insertar imágenes se utiliza la etiqueta `<img>` y el atributo `<src>` para definir la ruta de la imagen. Es bueno que las imágenes se guarden en su propia carpeta y por convención a esta carpeta se le llama img.  

**Nota** La etiqueta `<img>` es de solo apertura

 1.  Se crea una carpeta dentro de la página del sitio llamada img y guardamos en ella una imagen. La imagen la llamaremos "banner" en mi caso es formato "PNG" así que su nombre será "banner.png"

2. Agregar la imagen después de la barra de navegación.

```html
<nav>
	<a  href="index.html">Inicio</a>
	<a  href="about.html">Acerca de</a>
	<a  href="index.html#Contacto">Contacto</a>
</nav>
<img  src="img/banner.png">
```
3. En los hobbies usaremos una imagen de tipo vector. Una imagen de tipo vector es conocida como SVG y también su etiqueta es `<svg>`.  Para saber más de SVG revisar los anexos.

Puede usarse una de las páginas del anexo para generar un vector svg. Para este ejemplo se hará con la página de [Tabler Icons](https://tablericons.com/) la cual genera el código de SVG que se usará como imagen.

**Nota:** Como característica principal de una imagen vectorizada es que no se deforma y no se guarda como archivo aparte.

```html
<main>
<h2>Mis hobbies</h2>
<section>
<h3>Música</h3>
<svg  xmlns="http://www.w3.org/2000/svg"  class="icon icon-tabler icon-tabler-music"  width="44"  height="44"  viewBox="0 0 24 24"  stroke-width="1.5"  stroke="#2c3e50"  fill="none"  stroke-linecap="round"  stroke-linejoin="round">
<path  stroke="none"  d="M0 0h24v24H0z"  fill="none"/>
<circle  cx="6"  cy="17"  r="3" />
<circle  cx="16"  cy="17"  r="3" />
<polyline  points="9 17 9 4 19 4 19 17" />
<line  x1="9"  y1="8"  x2="19"  y2="8" />
</svg>
<p>Mis bandas favoritas son: Radiohead, NIN y Bright Eyes</p>
</section>
<section>
<h3>Programación</h3>
<svg  xmlns="http://www.w3.org/2000/svg"  class="icon icon-tabler icon-tabler-code"  width="44"  height="44"  viewBox="0 0 24 24"  stroke-width="1.5"  stroke="#2c3e50"  fill="none"  stroke-linecap="round"  stroke-linejoin="round">
<path  stroke="none"  d="M0 0h24v24H0z"  fill="none"/>
<polyline  points="7 8 3 12 7 16" />
<polyline  points="17 8 21 12 17 16" />
<line  x1="14"  y1="4"  x2="10"  y2="20" />
</svg>
<p>Prefiero programar en C# y Python</p>
</section>
<section>
<h3>Cine</h3>
<svg  xmlns="http://www.w3.org/2000/svg"  class="icon icon-tabler icon-tabler-movie"  width="44"  height="44"  viewBox="0 0 24 24"  stroke-width="1.5"  stroke="#2c3e50"  fill="none"  stroke-linecap="round"  stroke-linejoin="round">
<path  stroke="none"  d="M0 0h24v24H0z"  fill="none"/>
<rect  x="4"  y="4"  width="16"  height="16"  rx="2" />
<line  x1="8"  y1="4"  x2="8"  y2="20" />
<line  x1="16"  y1="4"  x2="16"  y2="20" />
<line  x1="4"  y1="8"  x2="8"  y2="8" />
<line  x1="4"  y1="16"  x2="8"  y2="16" />
<line  x1="4"  y1="12"  x2="20"  y2="12" />
<line  x1="16"  y1="8"  x2="20"  y2="8" />
<line  x1="16"  y1="16"  x2="20"  y2="16" />
</svg>
<p>Mi generos favoritos son Ciencia ficción y Terror</p>
</section>
</main>
```

En la siguiente sección se verán formularios.