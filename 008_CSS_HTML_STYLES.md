# Etiquetas HTML para estilo

En esta sección se definen las etiquetas HTML que tiene como característica agregar un estilo a un contenido HTML o agrupar un contenido HTML para modificar su contenido.

## Etiqueta </span>

La etiqueta `<span>` es una etiqueta neutra que permite agrupar un elemento sin aplicar ningún estilo. 

**Ejemplo**: Se tiene el siguiente párrafo

```html
<p>Lorem Ipsum is simply dummy text of the printing and typesetting industry. 
Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, 
when an unknown printer took a galley of type and scrambled it to make a type 
specimen book. It has survived not only five centuries, but also the leap into 
electronic typesetting, remaining essentially unchanged. It was popularised 
in the 1960s with the release of Letraset sheets containing Lorem Ipsum 
passages, and more recently with desktop publishing software like Aldus 
PageMaker including versions of Lorem Ipsum.</p>
```

Se desea que solo la palabra Lorem Ipsum este en color azul. Para ello se agregará la etiqueta `<span></span>` a las palabras Lorem Ipsum.

```html
<p><span>Lorem Ipsum</span> is simply dummy text of the printing and typesetting industry. 
Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, 
when an unknown printer took a galley of type and scrambled it to make a type 
specimen book. It has survived not only five centuries, but also the leap into 
electronic typesetting, remaining essentially unchanged. It was popularised 
in the 1960s with the release of Letraset sheets containing Lorem Ipsum 
passages, and more recently with desktop publishing software like Aldus 
PageMaker including versions of Lorem Ipsum.</p>
```

Ahora agreguemos una regla css, que aplique a un span.

```css
span{
 color:blue;
}
```

Se puede revisar el resultado el ejemplo E03.
