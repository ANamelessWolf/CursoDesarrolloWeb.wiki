
# HTML

El rol de `HTML` será generar la vista del sitio web, sin `HTML` no hay nada que ver en un sitio web. HTML significa por sus siglas en ingles `Hypertext Markup Language`, en español `Lenguaje de marcas de hipertexto`.

## Características del lenguaje

 - Sintaxis fácil
 - Manejo jerárquico mediante etiquetas
 - Código interpretado
 - Permite etiquetas con apertura o cerradura. Como por ejemplo `<h1></h1>` y `<br>`

## Estructura de HTML

El primer elemento es `<html>` el cual indica que el documento a leer será un archivo `html`. 
El archivo HTML se divide en `<head>` y `<body>`. 

 - `<head>` contendrá las configuraciones y los elementos que definen el comportamiento de la página HTML. 
 - `<body>` será el contenido visual de la página HTML.

Ejemplo del contenido de un archivo HTML

```html
<!doctype html>
<html>
<head>
	<!-- Codificación del sitio -->
  <meta charset="utf-8">
  <title>Mi sitio web</title>
  <!-- Metadata -->
  <meta name="description" content="Un formato básico de un archivo HTML5">
  <meta name="author" content="Orizon">
  <meta property="og:title" content="HTML5 Template">
  <meta property="og:type" content="website">
	<!-- Se agregá un icono al sitio -->
  <link rel="icon" href="/favicon.ico">
  <link rel="icon" href="/favicon.svg" type="image/svg+xml">
  <link rel="apple-touch-icon" href="/apple-touch-icon.png">
	<!-- Las hojas de estilo -->
  <link rel="stylesheet" href="css/styles.css?v=1.0">
</head>
<body>
  <!-- Contenido del sitio... -->
  <!-- Algunos scripts de JS -->
  <script src="js/scripts.js"></script>
</body>
</html>
```

## Creando un archivo HTML

Los sitios suelen tener configurados por defectos cargar el archivo index.* al momento de consultar una url. Por lo que nuestra página inicial debe llamarse `index.html`.

En el ejemplo 1, se muestra una página en HTML que escriba la palabra "Hola Mundo" en una etiqueta `<h1>`.

## Generando un layout básico

En HTML existe una gran variedad de etiquetas según lo que necesitemos. A continuación se describirán los pasos de una pagina de inicio que ejemplifique los distintos tipos de etiquetas. La página de inicio será como un perfil básico de una persona.

 1. Comenzamos generando la estructura básica del `html`. En `VsCode` al escribir el carácter `!` nos muestra un atajo para insertar un _template_ de `html`. 

```html
<!DOCTYPE  html>
<html  lang="en">
<head>
<meta  charset="UTF-8">
<meta  http-equiv="X-UA-Compatible"  content="IE=edge">
<meta  name="viewport"  content="width=device-width, initial-scale=1.0">
<title>Layout básico</title>
</head>
<body>

</body>
</html>
```
Continuaremos en la siguiente sección de __Textos__


