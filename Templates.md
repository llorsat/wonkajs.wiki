On wonkajs applications' contains a folder named templates that contains initially the file main.html.

main.html is an example of template, on this folder you must put all templates for this module. Is neccessary, because wonkajs read the templates folder for each application to include there templates on the index.html for build them on the fly.

When you generate the deploy, wonkajs read the folder templates on each application registered and write all that templates on index.html for build them on production.

Wonkajs templates use handlebars templates, so you can read about handlebars here.

This templates is an example of template that you can build on wonkajs:

```
<script type="text/x-handlebars-template" id="root-main-template">
  <div class="wjs-header">
    <h1>
      <p>I am running!</p>
      <small>This is your first wonkajs powered page.</small>
    </h1>
  </div>
  <div class="hero-unit">
    <h3>Getting started</h3>
    <p><small>Here a little help to start the fun:</small></p>
    <ol>
      <li>
        Run <strong>wonkajs app books</strong> to create your first application.
      </li>
      <li>
        Then run the local server with command: <strong>wonkajs server</strong>.
      </li>
      <li>
        Finally append to your url <strong>/#books</strong> and have fun.
      </li>
    </ol>
    <p><small>For more info, you can read the <a href="" title="">documentation</a>.</small></p>
  </div>
</script>
```

On this case this is an example of template, this example you can see it on root/templates/main.html.

With our templates you can use handlebars helpers, partials and all the handlebars features.

We've developed some handlebars helpers, you can look that on [wonkajs handlerbars helpers]().