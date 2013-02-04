Another component that's necessary is the collections, think about collections as an array of models.

For example, you could define a collection:

```javascript
collections.People = Bb.Collection.extend({
  model: models.Person
});
```

Basic use is just define a model for this collection, it means that you're defining the structure of data that our collections will got.

To instance this collection:

```
var people = new collections.People();
```

To add an model, you can do:

```
people.add([{
  first_name: 'Josue',
  last_name: 'Camara'
}, {
  first_name: 'Vicente',
  last_name: 'Mendoza'
}]);
```

To get all collection:

```
console.log(people.toJSON());
```

For more information about collections, you can read the [backbone.js documentation](http://backbonejs.org).