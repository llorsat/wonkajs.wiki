On wonkajs application there's a folder named templates that contains initially the file main.html.

main.html is an example of template, on this folder you must put all templates for this module. Is neccessary, because wonkajs read the templates folder for each application to include there templates on the index.html for build them on the fly.

When you generate the deploy, wonkajs read the folder templates on each application registered and write all that templates on index.html for build them on production.

Wonkajs templates use handlebars templates, so you can read about handlebars here.

This templates is an example of template that you can build on wonkajs:

```
!html

<script type="text/x-handlebars-template" id="root-main-template">
  <div class="wjs-header">
    <h1>
      <p>I am your application!</p>
      <small>You can custom this template into: <i>root/templates/main.html</i></small>
    </h1>
  </div>
  <div class="hero-unit">
    <h3>Other components:</h3>
    <ul>
      <li>
        <strong>Views:</strong> root/views.js
      </li>
      <li>
        <strong>Models:</strong> root/models.js
      </li>
      <li>
        <strong>Collections:</strong> root/collections.js
      </li>
    </ul>
    <p><small>For more info, you can read the <a href="" title="">documentation</a>.</small></p>
  </div>
</script>
```
