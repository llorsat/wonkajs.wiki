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

At this moment we have the template to display an input text field and the **ul** container when we will append the todos one by one.

Now, let's create another file into templates folder called **todo.html**, this will be used as template for the tasks that we'll display on the todo list. The content must looks like below:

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

Our model has an attribute defaults that define default values for our model when is created, completed is a flag that starts on false, because the tasks wouldn't be completed when are created.

Now we write the views.js file that manage the main template:

```javascript
(function(namespace) {

  var views = namespace.views;
  var collections = namespace.collections;

  var ENTER_KEY = 13; // We declare the enter key value as variable

  var getTemplate = function(name) { //This method is used to get Templates
    return hbs.compile($('#todos-' + name + '-template').html());
  }

  views.Main = Bb.View.extend({
    template: getTemplate('main'),
    //We set the event keypress for our input field
    events: {
      'keypress #new-todo': 'onAddTodo'
    },
    initialize: function() {
      var me = this;
      me.collection = new collections.Todos();
      //We set a listener to catch the add trigger on the collection to the method
      //onRenderTodo that exists on our view.
      me.listenTo(me.collection, 'add', me.onRenderTodo);
      me.counter = 0;
      me.render();
    },
    render: function() {
      var me = this;
      me.$html(me.template());
      return me;
    },
    //When you press ENTER_KEY on #new-todo field this function add a new model on the todos collection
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
    //With this method when you add any model to the collection we paint the new task on #todo-list selector
    onRenderTodo: function(todo) {
      var me = this;
      //Here we call the view Todo, that we define on future and execute render to paint on #todo-list selector.
      var todoView = new views.Todo({model: todo});
      me.$('#todo-list').append(todoView.render().$el);
    }
  });

})(todos);
```

We need the view for each todo on the list:

```javascript
(function(namespace) {
  
  ...
  //We set a new Todo view on views object
  views.Todo = Bb.View.extend({
    tagName: 'li', //We define that our todo will be a li tag
    template: getTemplate('todo'), //We get the todo template that we defined on out todo.html file
    events: {
      'click .toggle': 'onToggle' //Set the event click on element .toggle on out view
    },
    render: function() {
      var me = this;
      me.$html(me.template(me.model.toJSON())); //We fill the template with the todo model content
      return me; //Return me to paint on the selector when the parent view wants.
    },
    //When you click on checkbox, we update the model and the todo li element
    onToggle: function(e) {
      var me = this;
      var target = me.$(e.currentTarget);
      me.model.set('completed', target.prop('checked')); //updating attribute completed
      if (target.prop('checked')) {
        me.$('.task').css('text-decoration', 'line-through');
      } else {
        me.$('.task').css('text-decoration', 'none');
      }
    }
  });

})(todos);
```