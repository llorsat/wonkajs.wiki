En Wonka puedes instalar modulos de terceros conocidos como CANDIES, para muchos propositos.

Instalar candies es fácil:

```sh
$ wonkajs candy auth
```

**Considera** que si el candy que has instalado incluye hojas de estilo, tiene que importarlos en **stylesheets/ui.less**.

Tenemos un repositorio de candies en http://candies.wonkajs.com, donde puedes encontrar candies para propositos multiples.

Tenemos dos categorías para los candies **app** y **lib**.

### Candy app

Para construir un candy app, tienes que crear una aplicación con el comando **app**, coloca las bibliotecas, hojas de estilo, fuentes e imagenes en su respectiva carpeta.

Entonces, para crear tu candy, necesitarás escribir un archivo package.json dentro de la carpeta de tu app, donde estableceremos que hojas de estilos, fuentes, imagenes y bibliotecas serán importadas, por ejemplo:

```json
{
  "name": "auth",
  "description": "Authentication module for wonka.js",
  "version": "0.0.1",
  "author": "@jceb",
  "homepage": "",
  "_id": "auth@0.0.1",
  "resources": {
    "images": [
      "auth"
    ],
    "stylesheets": [
      "auth"
    ]
  },
  "libraries": [
    "backbone"
  ],
}
```

Entonces corre desde el directorio de tu proyecto, el comando:

```sh
$ wonkajs package auth
```

Y entonces deberás versionar la carpeta de tu app con git y pushear a http://github.com.

Si quieres registrar tu paquete como un candy, solo dirigete a http://candies.wonkajs.com, llena el formulario y eso es todo.

Ahora quien quiera puede instalar tu candy en su proyecto.

### Candy lib

Para construir un Candy lib, hay una pequeña diferencia, tienes que crear una carpeta en tu proyecto(Por ejemplo: bootstrap), entonces coloca tus bibliotecas, hojas de estilo, imagenes y fuentes en sus respectivas carpetas, escribe en esta carpeta el archivo package.json:

```json
{
  "name": "bootstrap",
  "description": "Bootstrap for wonka.js",
  "version": "0.0.1",
  "author": "@jceb",
  "homepage": "",
  "_id": "bootstrap@0.0.1",
  "resources": {
    "images": [
      "bootstrap"
    ],
    "stylesheets": [
      "bootstrap"
    ]
  },
  "libraries": [
    "bootstrap"
  ],
}
```

Finalmente escribe el comando:

```sh
$ wonkajs package bootstrap
```

Con esto, todas las bibliotecas, hojas de estilos, fuentes e imagenes serán importadas dentro de tu carpeta, ahora versioniza con git esta carpeta y subela a http://github.com. Por último registralo en http://candies.wonkajs.com y listo.
