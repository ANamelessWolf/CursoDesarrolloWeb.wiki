# Tamaños CSS Units

## Tamaño con pixeles

### ¿Qué es un píxel?

Es la mínima unidad en color representable en un monitor o pantalla y que forma parte de una imagen. `Pixel` es la abreviatura de _Picture Element_ en ingles y es equivale un punto en una imágen.

### ¿Qué es la Resolución?

La resolución se trata del número de `pixeles` que se pueden representar en el monitor. Así que un monitor cuya resolución máxima sea de 1024x768 puede representar hasta 768 líneas horizontales de 1024 `pixels` cada una. A mayor resolución mejor calidad de imagen de la pantalla.

### Tamaño en pantalla

El tamaño en pantalla `pixeles` se basa en la resolución del monitor. Por ejemplo un texto desplegado en un monitor con resolución de 1920x1200 y tamaño de fuente a 30 `pixeles` tendría aproximadamente una altura del 2.5% del tamaño de la pantalla.

Esto quiere decir que sin importar el tamaño del monitor mientras guarde la misma resolución siempre será de un 2.5%. 

Ya no es tan recomendado utilizar esta medida, por que ahora existen distintas pantallas que comparten resolución y tienen tamaños muy distintos. Por ejemplo un reloj, un celular, una tableta o una televisión.

## Unidades relativas

Las unidades relativas que se usan actualmente son `rem` y `em`. Se basan en dependencias, nos permiten adaptar su tamaño respecto a distintos elementos HTML.

## Tamaño con rem

Las unidades `rem` dependen directamente del elemento raíz de la página, o sea del tamaño de fuente del elemento `<html>`. Dicho tamaño se multiplica por el número que se está usando en la unidad `rem`. Se pueden realizar los cálculos de tamaño. usando la siguiente [calculadora](https://nekocalc.com/px-to-rem-converter). 

## Tamaño con em

Un error muy común es que se piensa que las unidades `em` son directamente relativas al elemento padre, solo es el caso cuando se ha definido el tamaño de fuente en el elemento padre, cuando no haya sido definido el elemento pueda heredar el tamaño fuente de su ancestro, que heredó o defina un tamaño en pixeles, si no lo hay el primer ancestro será la etiqueta `html`.


En el ejemplo 4, se muestra un header(`h2`) con tamaños en distintas unidades y se explica como estos fueron calculados.

## Recomendaciones

Para manejar los tamaños de fuente con `rem` existe un tamaño recomendado para el `html` que consiste en definir lo con el siguiente código.

```css
html{
  font-size:62.5%
}
```

Y dejar el valor que tenía el `html` para el `body`.

```css
body{
  font-size:16px;
}
```

Entonces cuando se use `rem`, usará el valor de `html` y cuando se use `em `se usará el valor del `body` si no se ha definido un tamaño en una etiqueta padre.


## Otros tamaños (CSS Units)

Los tamaños se clasifican en tamaños absolutos y relativos.

### Tamaños absolutos

Estos tamaños tienen una longitud fija. Estos tamaños no se recomiendan cuando se diseña para múltiples dispositivos por la variación entre la resolución y el tamaño de pantalla.

Sin embargo para un layout fijo como de impresión son ideales.

|Unidad	| Descripción |
|--|---|
|cm	|Centimetros|
|mm	|Millimetros|
|in	|pulgadas (1 in = 96px = 2.54cm)|
|pt	|puntos (1pt = 1/72 of 1in) |
|pc	|picas (1pc = 12 pt) |

Como se menciona anteriormente los Pixeles (px) dependen de la resolución. Así que para un dispositivo de baja resolución un `pixel` equivale a un punto, y para un dispositivo con alta resolución 1px implica múltiples puntos.

### Tamaños relativos

Estos tamaños dependen de una propiedad, son recomendados por que permiten rende-rizar un visor con distintos tamaños y una misma unidad.

|Unidad	| Descripción |
|--|---|
|ex| Realativo a la x-altura de la fuente casi no se usa|
|ch| El tamaño es relativo al tamaño cero |
|vw| Equivale al 1% del ancho del puerto de vista |
|vh| Equivale al 1% del alto del puerto de vista |	
|vmin| Equivale al 1% de la mínima dimensión del puerto de vista | 
|vmax| Equivale al 1% de la máxima dimensión del puerto de vista | 
|%| Relativo al elemento padre |

