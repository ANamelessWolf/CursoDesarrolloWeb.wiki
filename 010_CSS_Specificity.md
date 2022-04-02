# Especificidad

Define las reglas de como el navegador va a cargar las reglas css en el documento HTML.

1- Primero se cargan las reglas que están al inicio del archivo, si una regla definida aparece en el documento posteriormente y aplica para este mismo elemento se toma la última regla como válida. Solo se cambian las propiedades doblemente definidas, el nombre de una estilo en cascada implica que guardará los cambios de la regla anterior si la nueva no los modifica.
Esta regla la podemos resumir como **"El último tendrá prioridad"**

2. Si la especificidad de un elemento es mayor se tomará primero sin importar el orden definido. Ejemplo si defino el selector `p.principal{ color: blue; }` y después el estilo `p{ color: red}`. Como es más especifico el primero que dice que todos las clases con nombre principal tendrán color azul y la segunda dice que todos los párrafos serán rojos, se respeta la primera regla sin importar el orden.
Esta regla la podemos resumir como **"De lo particular a lo general."**