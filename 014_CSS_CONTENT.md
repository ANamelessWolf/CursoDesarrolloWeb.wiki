# Contenido 

En esta sección se explicará las distintas formas de acomodar un contenido HTML con CSS

## _Margin_ vs _Padding_

El `margin` agrega espacio de donde termina el elemento hacia afuera. El `padding` expande el contenido del elemento de donde termina el elemento hacia adentro.

## _Display_

Para distribuir el contenido CSS utiliza una propiedad llamada display, los más comunes son `block` y `inline`. Cabe destacar que todos los elementos HTML ya tendrán un valor por defecto en el _display_ {`block` ó `inline`}. 

Formalmente la propiedad display establece los tipos de visualización interna y externa de un elemento. El tipo externo establece la participación de un elemento en el `flow layout`; el tipo interno establece el `layout` de los hijos. 

Además de los diferentes tipos de caja de visualización, el valor de `none` permite desactivar la visualización. Cuando se utiliza `none`, los elementos descendentes también se desactivan.

### `display:block;`

Los elementos se colocan uno debajo del otro, como si fuesen bloques apilados, como los `<div>'s`.

### `display:inline;`

Los elementos se colocan en fila y una vez que se llega al final de la pantalla se salta a la siguiente línea.

### `display:flex`

Permite distribuir el contenido de los hijos en cajas iguales, por ejemplo para distribuir el contenido de manera equitativa se utiliza la propiedad  `justify-content`.

Ejemplo para distribuir el contenido con espacios iguales usamos

```css
    display: flex;
    justify-content: space-between;
```

Cuando se use `flex` se debe pensar en un diseño unidimensional, para contenido que va de izquierda a derecha o de abajo hacía arriba, cuando se piense en un diseño bidimensional se recomienda usar el `display:grid`

Para distribuir el contenido en horizontal usaremos la propiedad `row` y `row-reverse` y para distribuir de manera vertical usaremos `column` y `column-reverse`.

```css
    /*Horizontal*/
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    /*Vertical*/
    display: flex;
    flex-direction: column;
    justify-content: space-between;
```

Para alinear o centrar el contenido, por ejemplo cuando el contenido va de arriba hacia abajo podemos usar la propiedad `align-items`.

```css
    /*Centrado*/
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    align-items: center;
```





## Otras propiedades



```css
/ * Valores <display-outside> * /

display: block:;
display: inline;
display: run-in;

/ * Valores <display-inside> * /
display: flow;
display: flow-root;
display: table;
display: flex;
display: grid;
display: ruby;
display: subgrid;

/ * Valores <display-outside> más valores <display-inside> * /
display: block flow;
display: inline table;
display: flex run-in;

/ * Valores <display-listitem> * /
display: list-item;
display: list-item block;
display: list-item inline;
display: list-item flow;
display: list-item flow-root;
display: list-item block flow;
display: list-item block flow-root;
display: flow list-item block;

/ * Valores <display-internal> * /
display: table-row-group;
display: table-header-group;
display: table-footer-group;
display: table-row;
display: table-cell;
display: table-column-group;
display: table-column;
display: table-caption;
display: ruby-base;
display: ruby-text;
display: ruby-base-container;
display: ruby-text-container;

/ * Valores <display-box> * /
display: contents;
display: none;

/ * Valores <display-legacy> * /
display: inline-block;
display: inline-table;
display: inline-flex;
display: inline-grid;

/ * Valores globales * /
display: heredar;
display: initial;
display: unset;
```