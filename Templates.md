Todas las aplicaciones de un proyecto contienen una carpeta llamada **templates**, la cual inicialmente contiene el archivo **main.hbs**.

**main.hbs** es un ejemplo, en la carpeta templates tu debes colocar todas las plantillas para este módulo. Es necesario ya que al correr el servidor de desarrollo se leen todas las carpetas llamadas templates en cada aplicación declarada en el archivo **package.json** para incluir dichas plantillas en el archivo **index.hbs**.

Cuando generas el deploy del proyecto, se leen las carpetas templates en cada aplicación registrada y se escribe todas en un nuevo archivo **index.html** dentro de la carpeta para producción llamada **deploy**.

Las plantillas que usa Wonka.js son handlebars, Si quieres saber más sobre handlebars lee [aquí](http://handlebarsjs.com/).

Esta plantilla es un ejemplo de lo que puedes construir con handlebars dentro de wonkajs:

```
<script type="text/x-handlebars-template" id="root-main-template">
  <div class="wjs-header">
    <h1>
      <p>{{ title }}</p>
      <small>{{ topic }}</small>
    </h1>
  </div>
  <div class="hero-unit">
    <h3>{{ subtitle }}</h3>
    <p><small>{{ paragraph }}</small></p>
    <ol>
      {{ each collection }}
      <li> {{ attribute }} </li>
      {{/ each }}
    </ol>
  </div>
</script>
```

Con nuestras plantillas puedes utilizar handlebars helpers, partials y todas las características de handlebars.

Para más información lee la [documentación de handlebars](http://handlebarsjs.com).