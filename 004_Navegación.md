
# Navegación

En la sección anterior, se vio como organizar el contenido en HTML. Ahora veremos como navegar a distintos sitios web. Antes de navegar a distintos sitios web. Debemos agregar la sección de una barra de navegación `<nav>`.

1. Agregar la sección de barra de navegación después del `<header>` y antes de la primera sección `<section>`.

```html
<header>
	<h1>Miguel Alanis</h1>
</header>
<nav></nav>
<section>
<h2>Mi primer sitio web</h2>
<p>Este es un ejemplo de un sitio web, un parrafo</p>
</section>
```

2. En la sección de navegación se agregarán 3 links. Para agregar un link se utiliza la etiqueta **"Anchor Tag"'**(`<a>`) es una etiqueta HTML que permite definir las palabras "clicables" de un hipervínculo. Si un usuario hace clic sobre estas palabras, este será redireccionado a un apartado con más información. 

```html
<nav>
	<a>Inicio</a>
	<a>Acerca de</a>
	<a>Contacto</a>
</nav>
```

3. Ademas de agregar los links de navegación debemos definir hacia donde redireccionará. Esto se hace mediante un atributo llamado `href` de la etiqueta `<a>`. 

No se había hablado de atributos, así que se dará una breve explicación.

"Un atributo HTML es un valor o propiedad que añades a una etiqueta HTML, con el fin de otorgar una propiedad o un comportamiento específico a la propia etiqueta."

`href` será la URL del recurso asociado, así que asociaremos a las paginas de manera relativa.

```html
<nav>
	<a href="index.html">Inicio</a>
	<a href="about.html">Acerca de</a>
	<a href="index.html#Contacto">Contacto</a>
</nav>
```

Como se puede ver el último link redirecciona a una sección llamada contacto del index.html. Esta parte la veremos más adelante que se vean formularios.

Finalmente crear un nuevo archivo html que se llame `about.html`, con el siguiente contenido.

```html
<!DOCTYPE  html>
<html  lang="en">
<head>
<meta  charset="UTF-8">
<meta  http-equiv="X-UA-Compatible"  content="IE=edge">
<meta  name="viewport"  content="width=device-width, initial-scale=1.0">
<title>Acerca de</title>
</head>
<body>
<h1>Acerca de</h1>
</body>
</html>
```

En la siguiente sección veremos como agregar imágenes.
