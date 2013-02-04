One component on wonka.js applications are models that are used to allocate information. Considere it as a the smallest information unit.

With models you can allocate one set of information or form a collection, the collection is an array of models. The model is used to define the structure of the information.

So if you want to define a model:

```javascript
models.Person = Bb.Model.extend({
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
  /**/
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

For more information about models, you can read the [backbone.js documentation](http://backbonejs.org).