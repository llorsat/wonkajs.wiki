All wonka.js applications' contains a folder named **templates** that contains initially the file **main.html**.

**main.html** is an example, on the templates folder you must put all templates for this module. Is neccessary, because wonkajs read the folder named **templates** on each application declared on **package.json** to include their templates on the index.html for build them on the fly.

When you generate the deploy, wonka.js read the folder templates on each application registered and write all that templates on **index.html** for build them on production.

Wonka.js templates use handlebars templates, if you want, read about handlebars [here](http://handlebarsjs.com/).

This templates is an example of template that you can build on wonkajs:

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

With our templates you can use handlebars helpers, partials and all the handlebars features.

We have developed some handlebars helpers, you can look them on [wonkajs handlerbars helpers](https://github.com/llorsat/wonkajs/wiki/Handlebars-helpers).

For more information read the [handlebars documentation](http://handlebarsjs.com).