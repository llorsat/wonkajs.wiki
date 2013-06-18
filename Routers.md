Un componente de las aplicaciones son los ruteadores que son usados para administrar las urls en la aplicación.

Por ejemplo un ruteador común:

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

Con esta ruta, en tu navegador puedes visitar: ```http://localhost:9300/#``` or ```http://localhost:9300```.

Esta ruta corre y despliega la vista main en el selector **#container**.

Desde la versión 1.0.2 hemos integrado un administrador de sesión y dos argumentos extra para el router, que son:

* login_required
* logout_required

Estos dos argumentos en el ruteador son arreglos, si quieres restringir una url para ser accesible solo cuando el usuario es logueado, debes agregarla al arreglo login_required, por ejemplo:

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
      //TODO: lo que sea que home haga
    },

    login: function() {
      //TODO: lo que sea que login haga
    },

    register: function() {
      //TODO: lo que sea que el registro haga
    },

    logout: function() {
      //TODO: lo que sea que logout haga
    },

  });

  new namespace.Router();

})(root);
```

En este código tu defines que home y logout solo sean accesibles si el usuario está logueado y las urls login y register solo cuando el usuario no esté logueado.

Otra cosa añadida a los ruteadores es la redirección a home o a login, es decir cuando deseas acceder a urls en el arreglo de login_required y ya estas logueado, el ruteador redirecciona a **home_route** que es una variable definida en package.json. Esta variable por default es '/#home'.

Cuando intentas acceder a alguna url en logout_required y no estas logueado, el ruteador redirecciona a **login_route** que es otra variable en package.json. Esta variable por default es '/#login'.

Para hacer funcionar esto, necesitas un módulo de autenticación para ayudarte a administrar la sesión de usuario, te recomendamos este:

https://github.com/julianceballos/easy.auth.wonka

Es un módulo fácil de integrar a tu proyecto, pruebalo y esperamos te diviertas ;).

Para más información sobre los ruteadores, puedes leer la [documentación de backbone.js](http://backbonejs.org).