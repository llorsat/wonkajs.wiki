Vamos a suponer que quieres llamar a dos vistas con el nombre "Resultado", pero una va a servir para mostrar una lista de resultados para usuarios y otra para libros, siendo así, comunmente tendríamos que escribir lo siguiente:

```js
window.ResultadoUsuarios = Bb.View.extend({...});
window.ResultadoLibros = Bb.View.extend({...});
```

Pero como wonka da la premisa de modularizar, podemos simplemente crear dos aplicaciones:

```sh
$ wonkajs project usuarios
$ wonkajs project libros
```

Y en cada **views.js** de estas dos aplicaciones, definir la vista llamada "Resultado", sin necesidad de componer un nombre.

```js
...
  views.Resultado = Bb.View.extend({...});
...
```

Y si tenemos una tercera aplicación y queremos llamar a la vista Resultado de cada aplicación, podríamos hacer lo siguiente:

```js
new libros.views.Resultado();
new usuarios.views.Resultado();
```

Y si quieres invocar la vista "Resultado" dentro de cada **views.js** puedes llamarlas simplemente haciendo:

```js
new views.Resultado();
```

Esta capacidad está disponible gracias a la declaración de namespaces junto a cada aplicación que se crea en el proyecto, la declaración del namespace de tu proyecto se encuentra en el archivo **init.js**, por lo que es importante que no borres este archivo, o el contenido en él.