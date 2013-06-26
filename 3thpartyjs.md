Wonka.js permite incluir bibliotecas javascript de terceros, incluirlos es fácil, solo agregar los archivos a la carpeta **libraries** y en tu paquete en la sección libraries agrega el nombre del archivo sin la extension js, por ejemplo:

```javascript
...
libraries: [
  "bootstrap", //on filesystem this is: bootstrap.js
  "jquery" //on filesystem this is: jquery.js
]
...
```

Considerese que las bibliotecas serán cargadas en el orden declarado en **package.json**.
