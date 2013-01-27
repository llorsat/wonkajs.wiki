
## Internacionalization (i18n)

To generate language files:

```
$ wonkajs i18n
```

This command will find string on html and javascript file to localize.

To get this works, you must declare your string on javascript files with function **__**, for example:

```
var message = __('String to locale');
```

Or if you want to locale any string on any template, just use the handlebars helper:

```
<p>{{ __ "String to locale" }}</p>
```