One component of wonka.js applications are views that are used for manage the models and/or collections for paint data into the templates. If you want a reference, is like a controller on MVC paradigm.

For example a common root view on whatever application, needs the method initialize, render and other attributes. For example:

```javascript
views.Main = Bb.View.extend({
  /*This is the place where the view will be painted*/
  el: '#container', 
  templates: getTemplate('main'), 
  /*The name of the template, by convention the name of templates are:
      applicationName-fileName-template*/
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
