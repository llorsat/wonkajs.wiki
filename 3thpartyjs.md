Wonka.js allows to include 3th party javascript libraries, include them is easy, just add your files on **libraries** folder and add to your package.json on libraries section your libraries name without js extension:

```javascript
...
libraries: [
  "bootstrap", //on filesystem this is: bootstrap.js
  "jquery" //on filesystem this is: jquery.js
]
...
```

Considere that libraries will be loaded on order declared into **package.json** file.
