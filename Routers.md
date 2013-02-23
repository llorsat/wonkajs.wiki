One component of wonka.js applications are routers that are used for manage the urls on an application.

For example a common router:

```javascript
(function(namespace) {

  var Router = Backbone.Router.extend({
    
    routes: {
      '': 'main',
    },

    main: function() {
      var view = new namespace.views.Main();
      $('#container').html(view.render().$el);
    },

  });

  new Router();

})(root);
```

With this route, on browser you can visit: ```http://localhost:9300/#``` or ```http://localhost:9300```.

This route run and display the main view on the **#container** selector.

Since wonka.js version 1.0.2 we've integrated a session manager and two extra arguments for the router, these are:

* login_required
* logout_required

This two arguments on router are arrays, if you want to restrict an url to be accessible just when the user is logged in, maybe you want to add it to login_required array, for example:

```
(function(namespace) {

  namespace.Router = Backbone.Router.extend({
    
    routes: {
      'home': 'home',
      'login': 'login',
      'register': 'register',
      'logout': 'logout',
    },

    login_required: ['home', 'logout'],

    logout_required: ['login', 'register'],

    home: function() {
      //TODO: whatever home must do
    },

    login: function() {
      //TODO: whatever login must do
    },

    register: function() {
      //TODO: whatever register must do
    },

    logout: function() {
      //TODO: whatever logout must do
    },

  });

  new namespace.Router();

})(root);
```

You define that home and logout just can be accessible if the user is logged in and the urls login and register just when user is not logged in.

Another thing that router does since wonka.js 1.0.2 is that when you try to access to login_required url defined, router redirect to **home_route** that is an package.json attribute on the settings hash. This attribute by default is '/#login'.

When you try to access to any logout_required defined url, router redirect to **login_route**, another package.json attribute. This attribute by default is '/#home'.

To make this works, you need an authentication module to help you manage the user session, we recommend this:

https://github.com/julianceballos/easy.auth.wonka

Is an authentication module easy to integrate with wonka.js, try it and have fun ;).

For more information about routers, you can read the [backbone.js documentation](http://backbonejs.org).