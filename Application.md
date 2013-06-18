## Archivos de aplicación

Puedes iniciar una aplicación con el comando:

```
$ wonkajs app books
```

O con su shortcut:

```sh
$ wonkajs a books
```

Esto creará los siguientes archivos dentro del directorio del proyecto:

```
- books/
  collections.js
  init.js
  models.js
  -templates/
    main.hbs
  views.js
```

Cuando creas una aplicación, cada archivo realiza una función particular:

* init: Define el namespace para la aplicación. Esto permite modularizar un proyecto.
* router: Enruta urls a las vistas.
* models: Aquí es donde puedes definir tus modelos, que pueden estar conectados a un api o no.
* collections: Aquí puedes definir colecciones, que son un array de modelos, que pueden estar conectados a un api o no.
* views: Aquí están las vistas, estas vistas conectan con los modelos, colecciones y con las plantillas.
* templates: Este directorio contiene todas las plantillas de handlebars que se llenarán con los modelos y/o colecciones.