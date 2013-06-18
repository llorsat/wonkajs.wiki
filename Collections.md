Otro componente necesario son las colecciones, piensa en las colecciones como un arreglo de modelos.

Por ejemplo, podrías definir una coleccion como sigue:

```javascript
collections.People = Bb.Collection.extend({
  model: models.Person
});
```

El uso básico es solo establecer un módelo para la colección, esto quiere decir que estas definiendo el tipo de estructura que almacenará nuestra colección.

Para instancear esta colección:

```
var people = new collections.People();
```

Para agregar un objeto o un conjunto de objetos, puedes hacer:

```
people.add([{
  first_name: 'Josue',
  last_name: 'Camara'
}, {
  first_name: 'Vicente',
  last_name: 'Mendoza'
}]);
```

Para obtener toda la colección:

```
console.log(people.toJSON());
```

Para más información acerca de las colecciones, puedes leer la [documentación de backbone.js](http://backbonejs.org).