## Set language

Wonka.js has an internationalization engine, implement it is so easiest, all you have to do is add a language on the **package.json** file:

```
...
  "i18n": {
    "languages": [
      "en",
      "es"
    ],
...
```

##Locale strings

After this, you can edit any template, for example **root/templates/main.html**, edit the next code:

```
<h1>I'm running!</h1>
```

to:

```
<h1>{{ __ "I'm running!" }}</h1>
```

Also if you need to locale any string on any javascript file, you can do it with:

```
__('String to locale')
```
Then you can generate the language files, typing:

```
$ wonkajs i18n
```

This command will find string on html and javascript file to locale, then on folder **languages** you can find the json files with string, if you want to traslate from english to spanish, you'll must need edit the file **es.json**, for example:

```
{
  "I'm running!": "Estoy corriendo!"
}
```
Now visit your project on:

```
http://localhost:9300
```

## Testing

If you have installed firebug, you'll can type:

```
setLanguage('es')
```

And now you can reload your browser and you'll see that the title now says "Estoy corriendo!".

## How implements on real world project

If you want to implements a combobox or links to change the language of your project, you'll need to implements on any place the function **setLanguage** and inmediatly reload the page **location.reload(true)** or render again the current view.
