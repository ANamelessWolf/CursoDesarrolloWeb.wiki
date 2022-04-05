# Fuentes

Para modificar una fuente se utilizan las siguientes propiedades:

|Propiedad|Descripción|
|--|---|
|font	|Define una variedad de propiedades de fuente ||dentro de una declaración.|
|font-family	|Define una lista de fuentes para el ||elemento.|
|font-size	|Define el tamaño de fuente para el texto.|
|font-size-adjust	|Conserva la legibilidad del texto ||cuando se produce una reserva de fuentes.|
|font-stretch	|Selecciona una cara normal, condensada o expandida de una fuente.|
|font-style	|Define el estilo de fuente para el texto.|
|font-variant	|Especifique la variante de fuente.|
|font-weight	|Especifica el grosor del texto. |

## Agregar una fuente personalizada

Pueden utilizarse fuentes gratuitas, desde [Google fonts](https://fonts.google.com/). Ahí se pueden descargar, o agregar con un snippet de código.

Ejemplo: Al seleccionar el tipo de fuente Montserrat 300 y 700, nos aparece el siguiente snippet, que debemos agregar a las declaraciones de estilo de nuestro HTML principal

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;700&display=swap" rel="stylesheet">
```

De esta manera ya podemos usar la fuente

```css
font-family: 'Montserrat', sans-serif;
```