> Wonka.js es un framework javascript client-side hecho para mejorar la experiencia de programar webapps, priorizando la diversión, productividad, trabajo en equipo y código limpio. Wonka.js trabaja con convención sobre configuración y tiene dentro bibliotecas javascript populares como Backbone, jQuery, Handlebars y Bootstrap.

> Wonka.js te permite escribir webapps de forma modularizada durante el desarrollo y para producción comprimir todo tu proyecto.

### Instalar

Wonka.js no es un framework node.js, pero ha sido construido con ayuda de node.js para que sea usado en línea de comandos, por lo que para instalarlo requieres node.js y npm:

[Sigue estas instrucciones para instalar node.js y npm en tu sistema operativo.](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager)

Ahora que ya tienes node.js, falta instalar wonka.js, en tu consola escribe lo siguiente:

```sh
$ sudo npm install -g wonkajs
```

Al finalizar la instalación, verifica que wonka haya sido instalado correctamente, escribiendo:

```sh
$ wonkajs --version
```

Debe devolverte la versión 1.2.1 que es la más actual.

### Crear un proyecto

Como primer paso vamos a crear un proyecto que pueda ayudarte a entender como funciona wonka, escribe en tu consola:

```sh
$ wonkajs project biblioteca
```

Con esto se creará una carpeta llamada demo en tu directorio actual, con la siguiente estructura de archivos:

```
biblioteca:
  core/
  icons/
  main/
  stylesheets/
  fonts/
  images/
  libraries/
  root/
  manifest.webapp
  package.json
  index.hbs
```

### Correr el servidor

Para correr el proyecto, solo basta con ejecutar el comando:

```sh
$ wonkajs server
```

Una vez hecho esto, puedes ver tu proyecto en la url:

http://localhost:9300

Si por alguna razón tu puerto 9300 está ocupado, puedes correr el comando:

```sh
$ wonkajs server 9700
```

En ese caso, puedes ver tu proyecto en la url:

http://localhost:9700

### Crear una aplicación

Una aplicación es una sección dentro de tu proyecto, por ejemplo si haces una aplicación de biblioteca, podría haber las siguientes aplicaciones:

* usuarios
* libros

Para el caso de nuestro demo, vamos a crear una aplicación llamada "libros", esto lo puedes hacer con el comando:

```sh
$ wonkajs app libros
```

Una vez ejecutado el comando, a la estructura de tu proyecto se añadirá otra carpeta llamada "libros", con la siguiente arquitectura:

```
libros:
  templates/
    main.hbs
  models.js
  collections.js
  views.js
  router.js
  init.js
```

Ahora puedes visitar tu aplicación en la url:

http://localhost:9300/#libros

Ahora es momento de explicar un poco como funciona esta aplicación.

Cuando ingresas a la url http://localhost:9300/#libros, esta url llama a una ruta llamada "libros" definida dentro del archivo **router.js**, esta ruta "libros" ejecuta un método llamado "main", que carga la vista "Main", definida en el archivo **views.js** y esta vista a su vez pinta en el navegador el contenido de la plantilla **main.hbs**.

Este flujo se repite para toda aplicación que crees dentro de tu proyecto.

Si quieres añadir otra url a esta aplicación, podrías hacerlo, primero definiendo en **router.js** una url y una función que invocará esta ruta al ser visitada:

#### router.js

```js
(function(namespace) {

  var views = namespace.views;

  var Router = Backbone.Router.extend({
    
    routes: {
      'libros': 'main',
      //Aquí defines tu ruta y el nombre de la función que invocará:
      'libros/ciencia': 'ciencia'
    },

    main: function() {
      App.loadingBar.show();
      new views.Main({
        el: $('#container')
      });
    },
    
    //Aquí defines tu nueva función:
    ciencia: function() {
      //Esto sirve para mostrar una barra de progreso al cargar esta ruta
      App.loadingBar.show();
      new views.Ciencia({
        //Por default las vistas deben cargar en el contenedor, a menos que está fuera una subvista
        el: $('#container')
      });
    }

  });

  new Router();

})(mod);
```

#### views.js

Una vez definida la ruta y la función, hay que escribir nuestra vista, abrimos el archivo **views.js** y ponemos lo siguiente:

```js
(function(namespace) {

  var views = namespace.views;
  var collections = namespace.collections;
  var models = namespace.models;

  var getTemplate = function(name) {
    return hbs.compile($('#libros-' + name + '-template').html());
  }

  views.Main = Bb.View.extend({
    template: getTemplate('main'),
    initialize: function() {
      var me = this;
      me.render();
    },
    render: function() {
      var me = this;
      me.$el.html(me.template());
      App.loadingBar.set(100);
      App.loadingBar.changed(App.loadingBar.hide);
      return me;
    }
  });

  //Aquí definimos nuestra nueva vista
  views.Ciencia = Bb.View.extend({
    //Definimos la plantilla a utilizar
    template: getTemplate('ciencia'),
    initialize: function() {
      var me = this;
      me.render();
    },
    render: function() {
      var me = this;
      //Aquí llenamos nuestro contenedor con el contenido de la plantilla
      me.$el.html(me.template({}));
      //Una vez que ha cargado nuestra vista, quitamos la barra de carga
      App.loadingBar.set(100);
      App.loadingBar.changed(App.loadingBar.hide);
      return me;
    }
  });

})(mod);
```

#### templates/

Una vez definida nuestra vista, hay que escribir nuestra plantilla, para ello, vamos a crear el archivo **ciencia.hbs** en la carpeta templates.

```hbs
<script type="text/x-handlebars" id="libros-ciencia-template">
  <!-- Vamos a hacer nuestro proyecto localizable, para ello usaremos el helper de handlebars __ -->
  <h1>{{ __ "Libros de ciencia" }}</h1>
  <h2>{{ __ "Esta es una sección para listar libros de ciencia" }}</h2>
</script>
```

Con esto ya tenemos todo para que funcione nuestra nueva ruta y pinte en el contenedor principal el contenido de nuestra plantilla. Ahora solo corre el servidor y carga http://localhost:9300/#libros/ciencia

#### collections.js
Ahora vamos a añadir a la pantalla que se muestra cuando carga la url http://localhost:9300/#libros, la capacidad de añadir un libro a una lista de libros y que en cuanto la agreguemos, se muestre en la lista de resultados.

Para esto, vamos a declarar primero nuestra colección en el archivo **libros/collections.js**:

```js
(function(namespace) {

  var models = namespace.models;
  var collections = namespace.collections;

  //TODO: Add collections below
  collections.Libros = Bb.Collection.extend({
    model: models.Libro
  });

})(mod);
```

#### models.js

Vamos a definir nuestro modelo que será el tipo de estructura que contendra nuestra colección.

```js
(function(namespace) {

  var models = namespace.models;

  //TODO: Add models below
  models.Libro = Bb.Model.extend({});

})(mod);
```

Ahora vamos a modificar la vista principal "Main" en el archivo **libros/views.js**:

```js
(function(namespace) {

  var views = namespace.views;
  var collections = namespace.collections;
  var models = namespace.models;

  //Definamos la constante para la tecla ENTER
  var ENTER = 13;

  var getTemplate = function(name) {
    return hbs.compile($('#mod-' + name + '-template').html());
  }

  views.Main = Bb.View.extend({
    template: getTemplate('main'),
    //Definimos el evento para cuando se presione cualquier tecla
    events: {
      'keypress #libro': 'onAddBook',
    },
    initialize: function() {
      var me = this;
      me.collection = new collections.Libros();
      me.render();
    },
    render: function() {
      var me = this;
      me.$el.html(me.template());
      App.loadingBar.set(100);
      App.loadingBar.changed(App.loadingBar.hide);
      return me;
    },
    //Definición del método a ejecutar cuando se presione la tecla ENTER
    onAddBook: function(e) {
      e.preventDefault();
      e.stopPropagation();
      var me = this;
      var target = me.$(e.currentTarget)
      if (target.val() != '' && e.keyCode == ENTER) {
        //Agregamos un nuevo objeto a la colección
        me.collection.add({name: target.val()});
        //Limpiamos el campo de texto
        target.val('');
        //Generamos la vista de resultado, le pasamos donde va a pintar su contenido y la lista de libros
        new views.Resultado({
          el: me.$('#resultado'),
          collection: me.collection
        });
      }
    }
  });

  views.Resultado = Bb.View.extend({
    template: getTemplate('resultado'),
    initialize: function() {
      var me = this;
      me.render();
    },
    render: function() {
      var me = this;
      me.$el.html(me.template({
        libros: me.collection.toJSON()
      }));
      return me;
    }
  });

})(libros);
```

En este archivo estamos llamando a la plantilla "resultado", así que vamos a crear el archivo **libros/templates/resultado.hbs**.

```html
<script type="text/x-handlebars" id="libros-resultado-template">
  <ul>
  {{# each libros }}
    <li>{{ name }}</li>
  {{/ each }}
  </ul>
</script>
```

Y por último modificamos la plantilla **libros/templates/main.hbs** como sigue:

```html
<script type="text/x-handlebars-template" id="libros-main-template">
  <div class="container">
    <input type="text" id="libro">
  </div>
  <div id="resultado" class="container"></div>
</script>
```

Ahora carga la url http://localhost:9300/#libros, ingresa un nombre de un libro y luego enter, debe añadirse a la lista de resultados un nuevo elemento y debe limpiarse el campo de texto.

### Internacionalización (i18n)

Para que tu proyecto funcione con internacionalización, solo basta con editar el archivo package.json y en la sección de settings.i18n.languages añadir los códigos de idioma que desees soportar, por ejemplo:

```json
{
  "settings": {
    ...
    "i18n": {
      "languages": [
        //Por default el proyecto de wonka soporta inglés, cambiemos el orden de los idiomas para que es sea el principal
        "es",
        "en"
      ],
      ...
    },
    ...
  },
  ...
}
```

Ahora vamos a correr el comando para extraer las cadenas de internacionalización que hayamos colocado en archivos con extension **js**, **hbs** y **html**:

```sh
$ wonkajs i18n
```

Una vez hecho, generará 1 archivo por cada codigo de idioma que hayamos definido en el package.json, por default wonka carga la cadena original y si existe un valor para esta cadena, entonces carga el valor asignado en el archivo de idioma correspondiente.

Vamos a modificar el archivo **libraries/en.json**, no es necesario traducir **libraries/es.json**, ya que nuestro idioma por default es español y las cadenas que escribimos en nuestro archivo **hbs** están en español.

```json
{
  "Libros de ciencia": "Science books"
  "Esta es una sección para listar libros de ciencia": "This section is to list science books"
}
```

Guarda el archivo y ahora corre de nuevo tu servidor y auxiliate de tu consola del navegador para esto, si usas Firefox presiona **F12**, si usas Chrome **CTRL+ALT+i** o su equivalente en mac **CMD+ALT+i** y escribe lo siguiente:

```js
setLanguage('en'); location.reload(true)
```

Ahora veras que tu pagina se muestra en inglés, haz lo mismo pero con codigo 'es':

```js
setLanguage('es'); location.reload(true)
```

Y ahora la veras en español.

### Javascript libraries

Seguramente te estás preguntando ¿Cómo agrego bibliotecas o plugins a mi proyecto en wonka?.

Para añadir plugins puedes hacer:

* Descarga el paquete o biblioteca.
* Coloca los archivos javascript en la carpeta **libraries**.
* Coloca los archivos css en una carpeta con el nombre del plugin, dentro de la carpeta **stylesheets**.
* Coloca las imagenes dentro de una carpeta con el nombre del plugin, dentro de la carpeta **images**.
* Coloca las fuentes dentro de una carpeta con el nombre del plugin, dentro de la carpeta **fonts**.
* Modifica tus archivos **.css**, para llamarlos con la extension **.less**.
* Si los archivos llaman a algúna imagen, asegurate de reemplazar las rutas relativas por la variable: **@{images-route}** que apunta a la carpeta images.
* Si los archivos llaman a algúna fuente, asegurate de reemplazar las rutas relativas por la variable: **@{fonts-route}** que apunta a la carpeta fonts.
* Abre el archivo **stylesheets/ui.less** y haz import a tus archivos **.less**.
* Abre el archivo **package.json** y en la sección **environment.libraries** añade el nombre de los archivos **.js** que hayas agregado a la carpeta **libraries**.
* Listo, haz terminado de añadir tu plugin.

Para añadir una biblioteca, son muchos menos pasos:

* Pega los archivos **.js** en la carpeta **libraries**
* Abre el archivo **package.json** y en la sección **environment.libraries** añade el nombre de los archivos **.js** que hayas agregado a la carpeta **libraries**.
* Listo, haz terminado de añadir tu biblioteca.

Si quieres añadir una biblioteca desde algún CDN:

* Abre el archivo **index.hbs**.
* Antes del cierre de la etiqueta body(</body>), agregar tu código para llamar la biblioteca, P.E. <script src="http://maps.googleapis.com/maps/api/js?sensor=true" type="text/javascript"></script>
* Guarda cambios y listo!

#### Llamar componentes entre aplicaciones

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

#### Mandar a producción

Para que tu proyecto se vaya a producción, te proveemos de un comando muy útil:

```sh
$ wonkajs deploy
```

Que genera una carpeta deploy con todo tu código comprimido y tus carpetas de fuentes, imagenes, idiomas, iconos.

```
deploy:
  fonts/
  images/
  icons/
  languages/
  index.html
  main.css
  main.js
  package.json
  manifest.webapp
```

Esta carpeta puedes subirla en cualquier servidor de contenido estático y ya está, tienes tu aplicación corriendo. Felicidades!

### Aún más

Para conocer aún más de wonka, te dejamos estas ligas:

* [Backbone](http://backbonejs.org)
* [Underscore](http://underscorejs.org)
* [Handlebars](http://handlebarsjs.org)
* [jQuery](http://jquery.com)
* [Bootstrap](twitter.github.io/bootstrap)
* [Wonka API reference]()
