On wonka.js projects, there's a folder called stylesheets, this folder contains all the less files and images on **images** folder.

# LESS files

The file **ui.less** is the main file, where if you add another stylesheets, all you have to do is write the file as less on this folder or on a subfolder and on the ui.less add at the end of file:

```css
@import "file.less";
```

#Images

If you want to import images into less files just have to use the variable base-url:

```css
background: url("@{base-url}/logo.png");
```

If you want to import images on html files, just use the path **/images/**:

```html
<img src="/images/logo.png" alt="Logo">
```