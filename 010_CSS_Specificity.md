# Especificidad

La especificidad es la manera mediante la cual los navegadores deciden qué valores de una propiedad CSS son más relevantes para un elemento y cuales serán aplicados. La especificidad está basada en las reglas de coincidencia que están compuestas por diferentes tipos de selectores CSS.

A continuación mencionare un conjunto de reglas de cargado.

1. Cuando todos los elementos tienen la misma especificidad el orden de carga, será del inicio del documento hacia el final de la hoja de estilo.
2. Cuando una propiedad se define dos veces para el mismo elemento la regla que tendrá efecto será la última en aparecer en la hoja de estilo.
3. Las reglas para un mismo elemento son acumulables, lo que significa en cascada
4. Si la especificidad de un elemento es mayor tendrá prioridad sin importar su orden en el documento. 
5. Si una propiedad declara la palabra `!mportant` después de asignarle un valor a una propiedad, tendrá la prioridad máxima.

**Ejemplo**: A continuación mostraremos ejemplos aplicando estas reglas.

## Regla 1 y Regla 2

Se tiene el mismo tipo de selector(Clase), la misma especificidad y un `<div>` que agrega ambas clases. El color que tomará será el rojo sin importar
el orden en el que se agreguen en el `<div>`

```css
.divBlue{
 color:blue;
}
.divRed{
 color:red;
}
```

```html
<div class="divRed divBlue"></div>
```

## Regla 3

Se crea una regla que define un tamaño y luego una regla que define un color. Al agregarlas en el `<div>`, tomará ambas propiedades

```css
.divTam{
 width:100px;
 height:100px;
}
.divColor{
 color:red;
}
```

```html
<div class="divTam divColor"></div>
```

## Regla 4

Si defino el selector `p.principal{ color: blue; }` y después el estilo `p{ color: red}`. Como es más especifico el primero que dice que todos las clases con nombre principal tendrán color azul y la segunda dice que todos los párrafos serán rojos, se respeta la primera regla sin importar el orden.

```css
p.principal{
 color: blue;
}
p{
 color:red;
}
```

```html
<p class="principal"></p>
```

## Regla 5

Sin importar donde se defina !important siempre se aplicara

```css
p.principal{
 color: blue;
}
p{
 color:red!important;
}
```

```html
<p class="principal"></p>
```
