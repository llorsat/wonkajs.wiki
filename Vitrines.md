Wonka.js gives support for windows management, this feature include a taskbar for minimize and restore windows.

This runs thanks to [jquery.vitrine](https://github.com/galvarado/jquery-vitrine).

### How implement it?

```
createVitrine
```

##### arguments

```
options (hash):
  vitrineId (string) ex: 'window-container-id'
  vitrineTitle (string) ex: 'Window title'
  vitrineHeight (string, optional) default: '460px'
  vitrineWidth (string, optional) default: '750px'
callback (function)
```

#### Example

```
createVitrine({
  vitrineTitle: 'Titulo',
  vitrineId: 'id-container'
}, function() {
  new root.views.Configuration();
});
```

On your Configuration View on the application root, you must do:

```
(function(namespace) {

  var views = namespace.views;

  views.Configuration = Bb.View.extend({
    el: '#id-container',
    ...
  });
})(root);
```

And all the rest you've read to fill the template and render.

Don't run fast, to run vitrines, you need add to the index.html the div with the id **vitrine-footer**, before the body tag end.