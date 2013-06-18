Un componente de wonka.js son las vistas que son usadas para manejar los modelos y/o colecciones para pintar dentro de plantillas. Si quieres una referencia, es como un controlador en MVC.

Por ejemplo, una vista comúnmente tiene el método initialize, render y otro atributos:

```javascript
views.Main = Bb.View.extend({
  /*El nombre de la plantilla, por convención:
      {{ applicationName }}-{{ fileName }}-template
    En cada views.js existe una función getTemplate que recibe como parametro el nombre del fileName como string.
  */
  templates: getTemplate('main'), 
  render: function() {
    //Por convención, siempre al inicio de cualquier función debes definir la variable me como this, para prevenir accidentes.
    var me = this;
    var args = {};
    //Obten el contenedor **el** como selector y llena la plantilla con datos
    me.$el.html(me.template(args));
    return me;
  }
});
```

Otra cosa importante en las vistas son los eventos.

```
views.Main = Bb.View.extend({
  ...
  events: {
    'click #apply-button': 'onApply',
    'change #options': 'onChangeOptions',
    'dblclick #cancel-button': 'onCancel',
    'submit #search-form': 'onSearch'
  },
  onApply: function(e) {
    //Tu código para responder al clic en el boton #apply-button
  },
  onChangeOptions: function(e) {
    //Tu código para responder al change en #options
  },
  onCancel: function(e) {
    //Tu código para responder al doble click en el boton #cancel-button
  },
  onSearch: function(e) {
    //Tu código para responder al submit en el formulario #search-form
  }
});
```

Para más información sobre las vistas, puedes leer la [documentación de backbone.js](http://backbonejs.org).