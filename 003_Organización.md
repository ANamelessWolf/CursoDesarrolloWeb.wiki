# Organización del contenido en HTML

En esta sección se mostrará como organizar el contenido de HTML. Como se vio en la sección anterior, agregamos los textos. Pero están solo apilados, para organizarlos debemos estructurarlos. En un sitio web podemos ver que tenemos normalmente ya preestablecidas ciertas secciones. Como el titulo, secciones de noticias, entradas de blog, contenido lateral, barra de navegación y un pie de página.

HTML para agrupar u organizar nos ofrece un grupo de etiquetas como:

 - `<header>`: Agrupa el titulo o encabezado principal de la página
 - `<footer>`: Define el pie de página
 - `<nav>`: El área para los botones de navegación
 - `<main>`: El contenido principal de nuestro sitio web
 - `<section>`: Una sección de nuestro contenido principal
 - `<article>`: Similar a una sección indica un contenido para escribir un articulo
 - `<aside>`: Un contenido lateral para nuestro sitio web
 - `<div>`: Subdivide un contenido de nuestro sitio web

En el Ejemplo 3 se puede ver por colores como se distribuye estos contenidos.

El código se encuentra con el siguiente contenido desorganizado

```html
<!DOCTYPE  html>
<body>
<h1>Miguel Alanis</h1>
<h2>Mi primer sitio web</h2>
<p>Este es un ejemplo de un sitio web, un parrafo</p>
<h2>Mis hobbies</h2>
<h3>Música</h3>
<p>Mis bandas favoritas son: Radiohead, NIN y Bright Eyes</p>
<h3>Programación</h3>
<p>Prefiero programar en C# y Python</p>
<h3>Cine</h3>
<p>Mi generos favoritos son Ciencia ficción y Terror</p>
</body>
</html>
```

Se organizará de la siguiente manera:

 1. Se agregará el `h1` a la sección de `<header>`

```html
<header>
	<h1>Miguel Alanis</h1>
</header>
```

 2. Se agrega el `h2` junto con el párrafo`<p>` como una nueva sección `<section>`

```html
<section>
	<h2>Mi primer sitio web</h2>
	<p>Este es un ejemplo de un sitio web, un parrafo</p>
</section>
``` 
 3. Los hobbies será la sección principal `main` y cada hobbie sera subdivido en secciones.
 
```html
<main>
	<h2>Mis hobbies</h2>
	<section>
		<h3>Música</h3>
		<p>Mis bandas favoritas son: Radiohead, NIN y Bright Eyes</p>
	</section>
	<section>
		<h3>Programación</h3>
		<p>Prefiero programar en C# y Python</p>
	</section>
	<section>
		<h3>Cine</h3>
		<p>Mi generos favoritos son Ciencia ficción y Terror</p>
	</section>
</main>
```
 
 4. Se agrega una sección de `footer` con el contenido "derechos reservados"

```html
<footer>
	<p> Todos los derechos reservados.</p>
</footer>
```

En la siguiente sección se agregará una barra de navegación
