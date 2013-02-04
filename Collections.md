Another component necessary is the collections, think about collections as a models array.

For example, you could define a collection:

```javascript
collections.People = Bb.Collection.extend({
  model: models.Person
});
```

The basic use is just set a model for the collection, it means that you're defining the kind of structures that our collections will store.

To instance this collection:

```
var people = new collections.People();
```

To add an object or a set of objects, you can do:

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