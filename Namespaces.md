Wonka.js is a framework for backend developers, so on this framework you can use the awesome namespaces for create modules on your project.

### How it works?

On your application directory you have the **init.js** file that defines a folder as a module.

Another files that you have are the views, collections and models, these three files have all the code, inside a global function that runs when the file is loaded, this function has as argument the namespace object, this is the way we emulate the namespaces that are allowed on many backend programming languages:

```
(function(namespace) {
  // code here
})(root);
```

What we do is pass on the function the namespace structure, for example if we have an application called root, what wonka.js does is define on the window object the new object root that has the attributes views, collections and models that are the same names of the files on each application.

```javascript
window = {
  ...
  root = {
    views: {},
    models: {},
    collections: {}
  },
  ...
}
```

When you do add a new view on the views.js file:

```javascript
(function(namespace) {

  //Line below get the views attributes of root object
  var views = namespace.views;
  
  //Line below add the object Main to the views object on root object
  views.Main = Bb.View.extend({}); 

})(root);
```

As result the window object now looks like:

```
window = {
  ...
  root = {
    views: {
      Main: Bb.View.extend({})
    },
    models: {},
    collections: {}
  },
  ...
}
```

That's it, now don't forget instance the views, collections and models attributes on module namespace to read and/or write new backbone objects.