One component of wonka.js applications are routers that are used for manage the urls on an application.

For example a common router:

```javascript
(function(namespace) {

  namespace.Router = Backbone.Router.extend({
    
    routes: {
      '': 'main',
    },

    main: function() {
      var view = new namespace.views.Main();
      $('#container').html(view.render().$el);
    },

  });

  new namespace.Router();

})(root);
```

With this route, on browser you can visit: ```http://localhost:9300/#``` or ```http://localhost:9300```.

This route run the main view on root application and set that main view on the **#container** selector.

For more information about routers, you can read the [backbone.js documentation](http://backbonejs.org).