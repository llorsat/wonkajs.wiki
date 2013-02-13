On wonka.js projects, there's a folder called stylesheets, this folder contains all the less files, images on **images** folder and fonts on **fonts** folder.

# LESS files

The file **ui.less** is the main file, where if you add another stylesheets, all you have to do is write the file as less on this folder or on a subfolder and on the ui.less add at the end of file:

```css
@import "file.less";
```

#Images

If you want to import images into less files just have to use the variable images-route:

```css
background: url("@{images-route}/logo.png");
```

If you want to import images on html files, just use the path **/images/**:

```html
<img src="/images/logo.png" alt="Logo">
```

#Fonts

If you want to import fonts into less files just have to use the variable fonts-route:

```css
@font-face { font-family:Helvetica; src:url('@{fonts-route}/HelveticaMedium.otf'); }
```

If you want to import fonts on html files, just use the path **/fonts/**:

```html
<style>
@font-face { font-family:Helvetica; src:url('/fonts/HelveticaMedium.otf'); }
</style>
```

**IMPORTANT**

It's very important that when you want to call fonts or images files into stylesheets files, you'll must allocate your less files on any folder into stylesheets, this is necessary because the file **settings.less** defines the images-route and fonts-route as follows:

```css
@fonts-route: "../../fonts";
@images-route: "../../images";
```

And when you make deploy, the routes changes to:

```css
@fonts-route: "/fonts";
@images-route: "/images";
```

So, never use the relative path to images or fonts and remember that less files you write, must be on any folder into stylesheets folder.

Finally just import your less files on ui.less and that's it.