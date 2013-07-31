En wonka, puedes instalar aplicaciones de terceros, también conocidas como CANDIES, para cualquier proposito.

Instalar candies es muy fácil:

```sh
wonkajs candy auth
```

Tenemos un repositorio de candies en http://candies.wonkajs.com

Si quiere subir algún candy para algún proposito,sigue las siguientes instrucciones:

Crea una aplicación que funcione dentro de un proyecto de wonka, coloca tus hojas de estilo, tus imagenes, fuentes, bibliotecas, todo, como comunmente harías en un proyecto.

Luego, si quieres crear un candy, necesitas escribir en la carpeta de aplicación un archivo package.json, donde estableceras que hojas de estilos, fuentes, imagenes y bibliotecas serán importadas, por ejemplo:

```json
{
  "name": "auth",
  "description": "Modulo de autenticacion para wonka.js",
  "version": "0.0.1",
  "author": "@jceb",
  "homepage": "",
  "_id": "auth@0.0.1",
  "resources": {
    "images": [],
    "fonts": [],
    "stylesheets": [
      "auth"
    ]
  },
  "libraries": [
    "backbone"
  ],
}
```

Por último corre, en el directorio del proyecto el comando:

```sh
$ wonkajs package auth
```

Y finalmente necesitarás versionar tu carpeta con git y subirla a github.com.

Si quieres registrar tu paquete como candy, solo dirigete a http://candies.wonkajs.com, llena el formulario y eso es todo.

Ahora quien quiera puede instalar tu candy en su proyecto :).
