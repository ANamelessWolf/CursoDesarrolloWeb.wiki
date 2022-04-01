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

Las unidades `rem` dependen directamente del elemento raíz de la página, o sea del tamaño de fuente del elemento `<html>`. Dicho tamaño se multiplica por el número que se está usando en la unidad `rem`.

Ejemplo, si la etiqueta html tiene un tamaño de fuente 16px (tamaño por defecto), 10rem equivaldrían a 10*16px=160px. Así que, si se utiliza 1rem siempre será equivalente al tamaño definido en la etiqueta.
