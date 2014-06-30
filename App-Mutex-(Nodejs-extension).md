This project is a small Node.js extension that utilizes Window's Mutexes namely, [CreateMutex](http://msdn.microsoft.com/en-ca/library/windows/desktop/ms686927%28v=vs.85%29.aspx). This is used to detect whether the Node-webkit [application is running or not](http://stackoverflow.com/questions/800730/c-c-how-to-tell-if-a-program-is-already-running). This was used for Inno Setup to make sure that all applications were closed before setup runs.

Note that this only compatible with **Windows and Node-webkit applications.**

## Compile

Instructions for compiling this project is [here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Building-the-Source#5-build-application-mutex-nodejs-extension-windows).

## Add to Project

To add this to your project, you need **app-mutex.node** to your project and you need to reference it as usual with require.

```js
var mutex = require("./app-mutex");
```

## API Reference

### `mutex.create()`

```js
var mutex = require("./app-mutex");
var m = mutex.create("nw-Application");
```

**Params**: Specify any name for this mutex as a string.
**Return**: A number handler

This creates a mutex using Microsoft's Win32 C++ (wrapper for CreateMutex). Each mutex is just a number that is handled in the extension itself; this is similar to how setTimeout and setInterval are handled.

When the application closes, all mutexes will automatically close and get garbage collected so you do not necessarily need to destroy the mutexes. You should destroy them when you logically do not need them.

### `mutex.getName(m)`

**Params**: Handler that was gained by ```mutex.create```
**Return**: String name of the mutex if it exists, otherwise, it will return null

This gets the name of a previously created mutex.

### `mutex.destroy(m);`

**Params**: Handler that was gained by ```mutex.create```
**Return**: nothing

Destroys a mutex if exists. If it doesn't exist, nothing happens. You are not required to destroy the mutex before the application closes because it will automatically do it by itself.