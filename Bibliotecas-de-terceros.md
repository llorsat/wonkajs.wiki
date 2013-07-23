Seguramente te estás preguntando ¿Cómo agrego bibliotecas o plugins a mi proyecto en wonka?.

Para añadir plugins puedes hacer:

* Descarga el paquete o biblioteca.
* Coloca los archivos javascript en la carpeta **libraries**.
* Coloca los archivos css en una carpeta con el nombre del plugin, dentro de la carpeta **stylesheets**.
* Coloca las imagenes dentro de una carpeta con el nombre del plugin, dentro de la carpeta **images**.
* Coloca las fuentes dentro de una carpeta con el nombre del plugin, dentro de la carpeta **fonts**.
* Modifica tus archivos **.css**, para llamarlos con la extension **.less**.
* Si los archivos llaman a algúna imagen, asegurate de reemplazar las rutas relativas por la variable: **@{images-route}** que apunta a la carpeta images.
* Si los archivos llaman a algúna fuente, asegurate de reemplazar las rutas relativas por la variable: **@{fonts-route}** que apunta a la carpeta fonts.
* Abre el archivo **stylesheets/ui.less** y haz import a tus archivos **.less**.
* Abre el archivo **package.json** y en la sección **environment.libraries** añade el nombre de los archivos **.js** que hayas agregado a la carpeta **libraries**.
* Listo, haz terminado de añadir tu plugin.

Para añadir una biblioteca, son muchos menos pasos:

* Pega los archivos **.js** en la carpeta **libraries**
* Abre el archivo **package.json** y en la sección **environment.libraries** añade el nombre de los archivos **.js** que hayas agregado a la carpeta **libraries**.
* Listo, haz terminado de añadir tu biblioteca.

Si quieres añadir una biblioteca desde algún CDN:

* Abre el archivo **index.hbs**.
* Antes del cierre de la etiqueta body(</body>), agregar tu código para llamar la biblioteca, P.E. <script src="http://maps.googleapis.com/maps/api/js?sensor=true" type="text/javascript"></script>
* Guarda cambios y listo!