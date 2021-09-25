# Manejo de formularios


En esta sección se verá como implementar un formulario con los campos básicos. Para insertar un formulario en HTML se utiliza la etiqueta `<form>`. Un formulario tiene como función recolectar datos de un usuario que esta visitando nuestro sitio.

1. Para probar el formulario generaremos una sección de contacto después del grupo `<main>`. Para probar la redirección que realizamos en la sección de navegación agregaremos un atributo `id` con la palabra "Contacto". Más adelante se explicará cual es la función de este atributo.

```html
...
</main>

<section  id="Contacto">
	<h2>Contacto</h2>
</section>
```

2. Dentro de la sección agregamos una forma `<form>` y agregamos un mensaje para que nos contacten. El mensaje será "Llena los datos para contactarnos". Los campos se agrupan con la etiqueta `<fieldset>` y en las formas podríamos usar un párrafo`<p>` para insertar el texto, pero ellas tienen un campo dedicado llamado `legend`. Así que por convención es mejor usar este campo aunque tampoco sea obligatorio.

```html
<section  id="Contacto">

<h2>Contacto</h2>
	<form>
		<fieldset>
			<legend>Llena los datos para contactarnos</legend>
		</fieldset>
	</form>
</section>
```

3. Agregar los siguientes campos que se le solicitarán al usuario. Todos los campos que vamos a solicitar serán de tipo Inputbox `<input>`.  HTML no nos pedirá cerrar el input pero por convención si debe cerrarse por lo que al final del campo debera ingresarse una diagonal.

```html
	<input type="text" placeholder="Tu correo personal" />
```

Actualmente HTML5 soporta distintos tipos de entradas de texto con validaciones, por ejemplo para correos, teléfonos y números. En el anexo de esta sección se podrán ver los tipos de `<input>` para ingresar textos. 

Los campos son acompañados de una etiqueta que describe que campo hace referencia en el formulario. Esta descripción se define con la etiqueta `<label>`. 

Insertar los siguientes campos: Nombre, Teléfono, Correo y Comentario.

Para el caso del Comentario, se requiere que el usuario ingrese más de una línea. En HTML este campo no es un `<input>` si no la etiqueta `<textarea>`.

Los campos en los formularios tienen un atributo llamado `placeholder` este atributo permite mostrar un mensaje dentro del campo, con la funcionalidad de dar un tipo especifico al usuario de que debe ingresar.

```html
<form>
	<fieldset>
	<legend>Llena los datos para contactarnos</legend>
	<label>Nombre</label>
	<input  type="text"  placeholder="Nombre completo"/>
	<label>Telefono</label>
	<input  type="tel"  placeholder="Telefono personal"/>
	<label>Correo</label>
	<input  type="email"/>
	<label>Comentario</label>
	<textarea></textarea>
	</fieldset>
</form>
```
4. Para enviar la información del formulario debemos agregar un botón de enviar. Esto se puede realizar de dos maneras una usando un `<input>` de tipo `submit` y la otra creando un botón `<buttton>`
 - Caso I usando `<input>`, el texto del botón va en el atributo `value`

```html
<input  type="submit"  value="Enviar" />
``` 

 - Caso II usando `<button>`, el texto del botón va dentro de la etiqueta del botón.

```html
<button  type="submit">Enviar</button>
``` 

Los dos hacen exactamente lo mismo y se ven igual. Para este ejemplo usaremos `<input>`. 

5. Como práctica final agrupemos los campos con `<div>`. Los campos se agruparán por etiqueta y campo de entrada.

```html
<form>
	<fieldset>
		<legend>Llena los datos para contactarnos</legend>
		<div>
			<label>Nombre</label>
			<input  type="text"  placeholder="Nombre completo" />
		</div>
		<div>
			<label>Telefono</label>
			<input  type="tel"  placeholder="Telefono personal" />
		</div>
		<div>
			<label>Correo</label>
			<input  type="email" />
		</div>
		<div>
			<label>Comentario</label>
			<textarea></textarea>
		</div>
		<div>
			<input  type="submit"  value="Enviar" />
		</div>
	</fieldset>
</form>
```

En el ejemplo 4 se puede ver un catalogo con todos los controles que tiene disponible un formulario.

Con esta sección finaliza la sección de HTML5 básica. Se continuara con el modulo de CSS para darle estilo a esta página.