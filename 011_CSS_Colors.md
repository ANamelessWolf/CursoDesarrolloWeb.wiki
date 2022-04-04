# Colores

Los colores se pueden definir por nombres, la lista de nombres de colores se puede consultar en la siguiente [tabla](https://www.w3schools.com/colors/colors_names.asp).

Otras formas de definir colores incluyen 

## Código Hexadecimal

Los valores de código hexadecimal tienen dos formatos uno de 3 dígitos y otro de 6. La diferencia de uno es que utiliza el mismo carácter en posición par y el otro es más especifico. 

La nomenclatura es `#RRGGBB` o `#RGB` donde R=Rojo, G=Verde y B=Azul, Los valores hexadecimales van del 00 al FF. Para agregar transparencia se agrega un byte más, dando como resultado un canal alpha con los valores `#RRGGBBAA`.

Ejemplo el color negro lo definimos como `#000` o `#00000000`.

## Código RGB

Es similar al hexadecimal, pero los valores son decimales y van de 0 a 255, a nomenclatura es `rgb({RED}{GREEN}{BLUE})`. Ejemplo el color negro sería `rgb(0, 0, 0)`. Para agregar transparencia se utiliza la nomenclatura `rgba(0, 0, 0, 0)` siendo la última posición el canal alpha.

## Código HSL

El modelo HSL(del inglés Hue, Saturation, Lightness – Matiz, Saturación y Luminosidad), es un modelo de color en términos de sus componentes constituyentes. Su nomenclatura es `rgb({HUE}{SATURATION}{Lightness })`, a diferencia del RGB sus rangos son distintos, el primer campo `Hue` tiene un valor de grados que va de 0° a 360°, siendo 360° = 0°. La saturación y luminosidad son porcentajes de 0% a 100%. Para agregar transparencia se utiliza la nomenclatura `hsla(0, 0, 0, 0)` siendo la última posición el canal alpha.

Ejemplo el color negro sería `hsl(0, 0%, 0%)`. Para más información de los colores HSL revisar el siguiente [articulo](https://tsh.io/blog/why-should-you-use-hsl-color-representation-in-css/)




