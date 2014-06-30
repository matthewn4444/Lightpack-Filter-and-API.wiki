This project is a small Node.js extension that utilizes Window's Mutexes namely, [CreateMutex](http://msdn.microsoft.com/en-ca/library/windows/desktop/ms686927%28v=vs.85%29.aspx). This is used to detect whether the Node-webkit [application is running or not](http://stackoverflow.com/questions/800730/c-c-how-to-tell-if-a-program-is-already-running). This was used for Inno Setup to make sure that all applications were closed before setup runs.

Instructions for compiling this project is [here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/5-build-application-mutex-nodejs-extension-windows).

Note that this only compatible with **Windows and Node-webkit applications.**

## Add to Project

To add this to your project, you need **app-mutex.node** to your project and you need to reference it as usual with require.

```js
var mutex = require("./app-mutex");
```

## API Reference

### Create a mutex

```js
var mutex = require("./app-mutex");
var m = mutex.create("nw-Application");
```
Each mutex is just a number that is handled in the extension itself; this is similar to how setTimeout and setInterval are handled.

When the application closes, all mutexes will automatically close and get garbage collected so you do not necessarily need to destroy the mutexes. You should destroy them when you logically do not need them.