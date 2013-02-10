One component on wonka.js applications are models, that are used to allocate data. Considere it as the smallest information unit.

With the models you can allocate one set of information or build a collection, that is an array of models. The model is used to define the structure of the information on any collection.

The way to define a model:

```javascript
models.Person = Bb.Model.extend({
  //Default values for model instanced with empty arguments
  defaults: {
    first_name: 'Juan',
    last_name: 'Purata',
    age: 10
  },
  initialize: function() {
    //initialize your model if you want to set many attributes with other models or collections
    var me = this; //convention of start the function assigning me with this
    me.full_name();
  },
  /*function to join first_name with last_name*/
  full_name: function() {
    var me = this;
    me.set('full_name', me.get('first_name') + ' ' + me.get('last_name'));
  }
});
```

To implement it, you can generate an instance of this model, for example:

```javascript
var model = new models.Person();
```

If you want to connect your model or collection to remote server api, all you have to do is set on your package.json the attribute **api** to your url, for example:

```
{
...
  "settings": {
    ...
    "api": "http://200.13.11.20/api/v1/",
    ...
...
}
```

And on you model or collection, on the attribute function, just write a function that returns the url:

```
models.Model = Bb.Model.extend({
  url: function() {
    return uri('book'); //this will return: http://200.13.11.20/api/v1/book
  }
});
```

Or you could try:

```
models.Model = Bb.Model.extend({
  url: function() {
    return uri('book', 'science'); //this will return: http://200.13.11.20/api/v1/book/science
  }
});
```

For more information about models, you can read the [backbone.js documentation](http://backbonejs.org).