##Como funciona wonka.js?

Wonka.js tiene dos entornos, uno para desarrollo y otro para producción.

Así que encontrarás hacks para desarrollo y otros para producción.

###Crear project

Cuando corres el comando **project**, compiamos una plantilla de proyectos y establecemos unas variables, este script se encuentra en **scripts/project.js**.

###Correr el servidor

Cuando correr el servidor de desarrollo, escuchamos por el puerto 9300 o el que se establezca.

Cuando abres la url en tu navegador, validamos si te encuentras en la raíz, si es así leemos el archivo index.hbs en tu proyecto y lo compilamos con handlebars, este archivo index.hbs tiene secciones especificas donde escribe todos los scripts y las hojas de éstilos, tant para producción como para desarrollo. Y el resultado lo devuelve al navegador.

Despues, cada request genera que leamos el archivo especificado y lo devolvamos al navegador.

Este script está en **scripts/server.js**

###i18n

Cuando corres el comando i18n, buscamos en todos los archivos **.html**, **.hbs** and **.js**, excepto los archivos que se encuentren en las carpetas que hayan sido definidas en la propiedad **settings.i18n.blacklist** en el archivo **package.json** y finalmente escribimos las cadenas dentro de los correspondientes archivos de idioma en la carpeta languages.

Este script se encuentra en **scripts/i18n.js**

###app

Este comando lee la plantilla **templates/app**, establece el nombre de la aplicación y copia esta plantilla tu proyecto. Tambien agregamos la ruta de la aplicación al **package.json** en la sección **settings.environment.applications**.

Este script se encuentra en **scripts/application.js**

###deploy

Finalmente cuando has terminado tu código, puede generar la carpeta para mandar a deploy. Este comando comprime el javascript y hoja de estilos, copia las carpetas especificadas en **settings.deploy.folders** y las pone dentro del directorio **deploy**.

Igualmente obtiene el index.hbs y lo compila con handlebars, pasando una bandera development como false y todas las plantillas en cada aplicación definida, para generar el index.html que se escribe dentro de la carpeta **deploy**.

Este script se encuentra en **scripts/deploy.js**