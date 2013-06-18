### **Importante**

Antes de comenzar la explicación, te recomendamos leer los siguientes temas:

* [Aplicaciones](https://github.com/llorsat/wonkajs/wiki/Application)
* [Plantillas](https://github.com/llorsat/wonkajs/wiki/Templates)
* [Vistas](https://github.com/llorsat/wonkajs/wiki/Views)
* [Modelos](https://github.com/llorsat/wonkajs/wiki/Models)
* [Colecciones](https://github.com/llorsat/wonkajs/wiki/Collections)
* [Rutas](https://github.com/llorsat/wonkajs/wiki/Routers)

Donde explicamos más profundamente cada concepto.

===

Ok, vamos a inspeccionar la forma de crear un sencillo todo list.

Lo primero es crear un proyecto:

```sh
$ wonkajs p todoapp
```

Vamos al directorio de nuestro proyecto:

```sh
$ cd todoapp
```

Ahora debemos crear la aplicación:

```sh
$ wonkajs a todos
```

Corremos el servidor:

```sh
$ wonkajs s
```

Ahora podríamos visitar nuestra aplicación:

```
http://localhost:9300/#todos
```

Lo primero para construir esta todo list es preparar la plantilla, en tu aplicación hay un archivo main.hbs dentro de la carpeta templates, esto es una plantilla que usa la vista principal para desplegar contenido, vamos a editarla hasta que se vea como esto:

```html
<script type="text/x-handlebars-template" id="todos-main-template">
  <div class="wjs-header">
    <h1>
      TodoApp
    </h1>
  </div>
  <div class="hero-unit">
    <input id="new-todo" class="input-xlarge" type="text" name="" value="" placeholder="Type a todo" autofocus>
    <p>
      <small>Enter to save your todo</small>
    </p>
    <ul id="todo-list"></ul>
  </div>
</script>
```

Hasta este momento hemos preparado la plantilla para mostrar un input text field y una lista **ul** donde pondremos los todos uno por uno.

Ahora crearemos otra plantilla llamada todo.hbs,  esta será utilizada para cada tarea que desplegaremos en la lista de todos.

```html
<script type="text/x-handlebars-template" id="todos-todo-template">
  <input class="toggle" type="checkbox" name="" value="" {{# if completed }}checked{{/ if }}> 
  <span class="task">{{ title }}</span>
</script>
```

Para administrar las tareas necesitamos una coleccion que nos permite agregar una nueva tarea. Para la coleccion necesitamos un modelo, así que editaremos los archivos **collections.js** y **models.js**.

collections.js:

```javascript
(function(namespace) {
  
  var collections = namespace.collections;
  var models = namespace.models;

  collections.Todos = Bb.Collection.extend({
    model: models.Todo
  });

})(todos);
```

models.js:

```javascript
(function(namespace) {
  
  var models = namespace.models;

  models.Todo = Bb.Model.extend({
    defaults: {
      completed: false
    }
  });

})(todos);
```

Nuestro modelo tiene un atributo defaults, que define los valores con los que iniciará este modelo al ser creado, completed es una bandera que comienza como falso, ya que las tareas no pueden iniciar como completadas al ser creadas, no crees?.

Ahroa editaremos views.js, para administrar nuestra plantilla main.hbs y la colección de tareas:

```javascript
(function(namespace) {

  var views = namespace.views;
  var collections = namespace.collections;

  var ENTER_KEY = 13; // Declaramos el valor numérico de la tecla enter

  var getTemplate = function(name) { //Este método es usado para obtener las plantillas del módulo
    return hbs.compile($('#todos-' + name + '-template').html());
  }

  views.Main = Bb.View.extend({
    template: getTemplate('main'),
    //Definimos un evento para cuando se presiona una tecla en el campo #new-todo
    events: {
      'keypress #new-todo': 'onAddTodo'
    },
    initialize: function() {
      var me = this;
      me.collection = new collections.Todos();
      //Establecemos un listener para ligar el evento add en la coleccion al método onRenderTodo en nuestra vista.
      me.listenTo(me.collection, 'add', me.onRenderTodo);
      me.counter = 0;
      me.render();
    },
    render: function() {
      var me = this;
      me.$el.html(me.template());
      return me;
    },
    //Cuando presionas ENTER_KEY en #new-todo esta funciona agrega un módelo en la coleccion de todos
    onAddTodo: function(e) {
      var me = this;
      var target = me.$(e.currentTarget);
      var title = target.val();
      if (title != '' && e.keyCode == ENTER_KEY) {
        me.counter++;
        me.collection.add({
          title: title,
          id: me.counter
        });
        target.val('');
      }
    },
    //Con este método, cuando agregas algún módelo a la colección, se pinta una nueva tarea en el selector #todo-list
    onRenderTodo: function(todo) {
      var me = this;
      //Aquí llamamos la vista Todo, que se definirá en el futuro y que ejecutará la función render, para devolver una plantilla para agregar a #todo-list.
      var todoView = new views.Todo({model: todo});
      me.$('#todo-list').append(todoView.render().$el);
    }
  });

})(todos);
```

Necesitamos la vista para cada todo en #todo-list:

```javascript
(function(namespace) {
  
  ...
  //Establecemos una nueva vista
  views.Todo = Bb.View.extend({
    tagName: 'li', //Definimos que nuestra vista será una etiqueta li
    template: getTemplate('todo'), //Obtenemos la plantilla definida en el archivo todo.hbs
    events: {
      'click .toggle': 'onToggle' //Definimos el evento click en el elemento .toggle para esta vista
    },
    render: function() {
      var me = this;
      me.$el.html(me.template(me.model.toJSON())); //Llenamos la plantilla con el módelo correspondiente
      return me; //Devolvemos esta vista para pintar donde se requiera.
    },
    //Cuando haces click en el checkbox, se debe actualizar el estado del modelo, tanto en el modelo dentro de la coleccion, como en la interfaz.
    onToggle: function(e) {
      var me = this;
      var target = me.$(e.currentTarget);
      me.model.set('completed', target.prop('checked')); //actualizando el atríbuto completed en el módelo
      if (target.prop('checked')) {
        me.$('.task').css('text-decoration', 'line-through');
      } else {
        me.$('.task').css('text-decoration', 'none');
      }
    }
  });

})(todos);
```

Finalmente visita el nuevo proyecto, para visualizar los cambios:

```
http://localhost:9300/#todos
```

