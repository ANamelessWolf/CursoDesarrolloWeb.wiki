# Manejo de Textos

Continuando con el layout de la sección anterior. En esta se mostrará cuales son las formas de ingresar textos en HTML. A continuación se listan los pasos para agregar los textos.

 1. Agreguemos un encabezado(_header_) con nuestro nombre. HTML utiliza como encabezados las etiquetas del `<h1>` a `<h6>`. En donde la etiqueta indica al explorador cual es el contenido más importante, teniendo la mayor jerarquía la etiqueta `<h1>`.

Así que agreguemos nuestro nombre con la etiqueta `<h1>` dentro del `<body>`

```html
<body>
<h1>Miguel Alanis</h1>
</body>
```

Ademas de nuestro nombre agreguemos un segundo encabezado con `<h2>` que contenga la leyenda `Mi primer sitio web`

```html
<body>
<h1>Miguel Alanis</h1>
<h2>Mi primer sitio web</h2>
</body>
```

En el ejemplo 2, se pueden visualizar los distintos tipos de encabezados. Ahí se ejemplifica como cambia el tamaño de ellos según su importancia.

__*Notas__: 

 - El tamaño de los encabezados no es fijo y se puede cambiar con CSS.
 - Por convención no debería haber más de un `<h1>`, por que se refiere al encabezado de máxima importancia del sitio web

 2. Agregar un párrafo. Los párrafos se usan para ingresar un texto de cualquier contenido, normalmente se usan después de un encabezado. Se utiliza la etiqueta `<p>` para denotar un párrafo. Después del `<h2>` agregaremos una breve descripción de nuestro sitio web inicial.

```html
<h2>Mi primer sitio web</h2>
<p>Este es un ejemplo de un sitio web, un parrafo</p>
```

__*Notas__: 

 - Utilizar `<p>` para el contenido de texto más genérico de nuestro sitio web


 3. Agreguemos una nueva sección. A esta sección le daremos un nuevo encabezado. Con la misma importancia que la anterior `<h2>` llamemos la "Mis _hobbies_". Creemos tres hobbies, el hobby contendrá un encabezado de menor jerarquía `<h3>` y un párrafo `<p>` que describa algo sencillo sobre el tema.

```html
<h2>Mis hobbies</h2>
<h3>Música</h3>
<p>Mis bandas favoritas son: Radiohead, NIN y Bright Eyes</p>
<h3>Programación</h3>
<p>Prefiero programar en C# y Python</p>
<h3>Cine</h3>
<p>Mi generos favoritos son Ciencia ficción y Terror</p>
```

En la siguiente sección se mostrará como distribuir el contenido.
