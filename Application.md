## App files

You can start an app with the command:

```
$ wonkajs app books
```

This will create the next files on project directory:

```
- books/
  collections.js
  init.js
  models.js
  -templates/
    main.html
  views.js
```

When you create an application, each files does:

* init: Define the namespace for the application. This allows to modularize the project.
* router: Routes urls to views on any application.
* models: Here is where you can define your models, those can be connected to any api or not.
* collections: Here you can define your collections, this is like an array of models, those can be connected to any api or not, just like models.
* views: Here there are the views, this views connect the models or collections with the templates.
* templates: Here are your html templates, that will be used for views, to fill with models or collections data.

##Demo

Let's inspect the way to create an little todo app.

First we have to create an application:

```sh
$ wonkajs app todos
```

Now you can visit the todo app on:

```
http://localhost:9300/#todos
```

The first thing to build our todo app is prepare the template, on your new application you have a file called **main.html**, this is the template file that use the main view to display content, so let's edit it, until it seems like:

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

Let's create another file into templates folder called **todo.html**, this will be used as template for the tasks that we'll display on the todo list. The content must looks like below:

```html
<script type="text/x-handlebars-template" id="todos-todo-template">
  <input class="toggle" type="checkbox" name="" value="" {{# if completed }}checked{{/ if }}> 
  <span class="task">{{ title }}</span>
</script>
```

To manage the tasks we need a collection that allow us to add new task. For the collection structure we need a model, so let's edit our **collections.js** and **models.js**.

The collections.js file content:

```javascript
(function(namespace) {
  
  var collections = namespace.collections;
  var models = namespace.models;

  collections.Todos = Bb.Collection.extend({
    model: models.Todo
  });

})(root);
```

The models.js file content:

```javascript
(function(namespace) {
  
  var models = namespace.models;

  models.Todo = Bb.Model.extend({
    defaults: {
      completed: false
    }
  });

})(root);
```

Now we write the views.js file that manage the main template:

```javascript
(function(namespace) {

  var views = namespace.views;
  var collections = namespace.collections;

  var ENTER_KEY = 13;

  var getTemplate = function(name) {
    return hbs.compile($('#todos-' + name + '-template').html());
  }

  views.Main = Bb.View.extend({
    template: getTemplate('main'),
    events: {
      'keypress #new-todo': 'onAddTodo'
    },
    initialize: function() {
      var me = this;
      me.collection = new collections.Todos();
      me.listenTo(me.collection, 'add', me.onRenderTask);
      me.counter = 0;
      me.render();
    },
    render: function() {
      var me = this;
      me.$html(me.template());
      return me;
    },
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
    onRenderTask: function(todo) {
      var me = this;
      var todoView = new views.Todo({model: todo});
      me.$('#todo-list').append(todoView.render().$el);
    }
  });

  views.Todo = Bb.View.extend({
    tagName: 'li',
    template: getTemplate('todo'),
    events: {
      'click .toggle': 'onToggle'
    },
    render: function() {
      var me = this;
      me.$html(me.template(me.model.toJSON()));
      return me;
    },
    onToggle: function(e) {
      var me = this;
      var target = me.$(e.currentTarget);
      me.model.set('completed', target.prop('checked'));
      if (target.prop('checked')) {
        me.$('.task').css('text-decoration', 'line-through');
      } else {
        me.$('.task').css('text-decoration', 'none');
      }
    }
  });

})(todos);
```