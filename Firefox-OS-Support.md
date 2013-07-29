Wonka.js make by default your application supported for Firefox OS.

What do you get?

When you initialize your project...

```
$ wonkajs project library
```

You get on 1.2.1 version an additional file called **manifest.webapp** that's used for Firefox OS installation process.

Also, we've added an installation button to display on your website, when it loads on Firefox OS.

If you don't want to display this installation button, just open **package.json** file and change the value of **settings.installable** to false.

If you want to read more about Firefox OS: https://developer.mozilla.org/en-US/docs/Mozilla/Firefox_OS.