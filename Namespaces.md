Wonka.js es un framework diseñado para la creación de aplicaciones grandes o pequeñas, donde un equipo de programadores estará trabajando sobre ellas, por lo que hemos permitido la definición de namespaces para la correcta modularización de tu proyecto.

### ¿Cómo funciona?

En el directorio de tu aplicación, tiene el archivo **init.js** que define un namespace llamado igual que la carpeta que lo contiene.

Otros archivos que tienes son las vistas, colecciones y modelos, estos archivo tiene todo el codigo dentro de una función que se autoejecuta y que el unico parametro que recibe es el namespace como objeto, con esto emulamos los namespaces como se manejan en varios lenguajes de programación:

```
(function(namespace) {
  // Tu código aquí
})(root);
```

Lo que hacemos es pasar a la función el namespace como objeto, por ejemplo, si tenemos una aplicación llamada root(que así será, porque wonka.js crea esta aplicación por default al crear un nuevo proyecto), lo que hace wonka es definir dentro del objeto window del navegador un nuevo elemento llamado 'root' que tiene otros 3 elementos llamados como cada archivo en la aplicación, es decir views, collections y models, esto se percibe de la siguiente forma:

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

Cuando agregas una nueva vista en el archivo views.js:

```javascript
(function(namespace) {

  //La linea de abajo obtiene el atributo views dentro del objeto window.root
  var views = namespace.views;
  
  //La linea de abajo agrega al objeto window.root.views un nuevo elemento llamado Main.
  views.Main = Bb.View.extend({}); 

})(root);
```

Como resultado, el objeto window queda de la siguiente forma:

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

Eso es todo, ahora no olvides instanciar las vistas, colecciones y modelos en el namespace del módulo, para leer y/o escribir nuevos objetos de backbone.