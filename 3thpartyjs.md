Wonka.js has the feature to allows to include 3th party javascript libraries, include them is easy, just add your files on **libraries** folder and add to your package.json on libraries section your libraries without js extension:

```javascript
...
libraries: [
  "bootstrap", //on filesystem this is: bootstrap.js
  "jquery" //on filesystem this is: jquery.js
]
...
```

The libraries are loaded on order declared by the package.json.
