One component of wonka.js applications are views that are used for manage the models and/or collections for paint data into the templates. If you want a reference, is like a controller on MVC paradigm.

For example a common root view on whatever application, needs the method initialize, render and other attributes.

```javascript
views.Main = Bb.View.extend({
  /*This is the place where the view will be painted*/
  el: '#container', 
  /*The name of the template, by convention:
      {{ applicationName }}-{{ fileName }}-template
    On each views.js exista function getTemplate that receive as param the fileName as string.
  */
  templates: getTemplate('main'), 
  initialize: function() {
    //initialize your view and execute the render method
    //By convention, always at start of any function you'll must define me variable as this
    var me = this;
    //Execute the method render
    me.render();
  },
  render: function() {
    var me = this;
    var args = {};
    //Get the el as selector and fill with the generated template html
    me.$html(me.template(args));
  }
});
```

The function ```me.$html()``` is not just an equivalent of ```me.$el.html()```, this function fill the container with html, but this method resolve a problem when you make that two views use the same container.

Wonka.js has many equivalent functions for common query functions on jquery that are used by backbone, the list of equivalents are:

* .$children -> .$el.children
* .$parent -> .$el.parent
* .$trigger -> .$el.trigger

Other important things on views are the events, for example:

You can define many events on the backbone view object.

```
views.Main = Bb.View.extend({
  ...
  events: {
    'click #apply-button': 'onApply',
    'change #options': 'onChangeOptions',
    'dblclick #cancel-button': 'onCancel',
    'submit #search-form': 'onSearch'
  },
  initialize: function() {
    ...
  },
  onApply: function(e) {
    //Your code to handle click here
  },
  onChangeOptions: function(e) {
    //Your code to handle change here
  },
  onCancel: function(e) {
    //Your code to handle double click here
  },
  onSearch: function(e) {
    //Your code to handle submit here
  }
});
```

For more information about views, you can read the [backbone.js documentation](http://backbonejs.org).