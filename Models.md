Un componente en las aplicaciones son los models, que son usados para almacenar información. Se consideran la unidad más pequeña de información.

Con los modelos puedes almacenar un conjunto de información o construir una colección, que es un arreglo de modelos.

La forma de definir un módelo:

```javascript
models.Person = Bb.Model.extend({
  //Valores por defecto cuando el módelo es instanciado con parametros vacios
  defaults: {
    first_name: 'Juan',
    last_name: 'Purata',
    age: 10
  },
  initialize: function() {
    //Inicialización del módelo, si quieres establecer algunos atributos con otros modelos, colecciones o funciones internas.
    var me = this; //convención de asignar this en la variable me al inicio de cualquier función.
    me.full_name();
  },
  /*función para unir first_name con last_name y establecer el nuevo atributo*/
  full_name: function() {
    var me = this;
    me.set('full_name', me.get('first_name') + ' ' + me.get('last_name'));
  }
});
```

Para implementarlo, puedes generar una instancia del modelo, por ejemplo:

```javascript
var model = new models.Person();
```

Si quieres conectar tu modelo o coleccion a un api remota, todo lo que tienes que hacer es definir en el archivo package.json el atributo api, apuntando a la url base de tu api, por ejemplo:

```
{
...
  "settings": {
    ...
    "api": "http://200.11.12.13/api/v1/",
    ...
...
}
```

Y en tu modelo o coleccion, defines el atributo url como una función:

```
models.Model = Bb.Model.extend({
  url: function() {
    return uri('book'); //Esto devolverá: http://200.11.12.13/api/v1/book
  }
});
```

O puedes intentar:

```
models.Model = Bb.Model.extend({
  url: function() {
    return uri('book', 'science'); //Esto devolverá: http://200.11.12.13/api/v1/book/science
  }
});
```

Para más información sobre modelos, puedes leer la [documentación de backbone.js](http://backbonejs.org).