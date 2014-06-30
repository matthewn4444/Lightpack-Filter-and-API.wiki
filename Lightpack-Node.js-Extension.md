You can interface with the Lightpack device using Node.js using this C++ wrapper extension. 

Note that this only compatible with **Node-webkit applications.**

## Compile

Instructions for compiling this project is [here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Building-the-Source#3-build-lightpack-nodejs-extension).

## Add to Project

To add this to your project, you need **lightpack.node** to your project and you need to reference it as usual with require.

```js
var lightpack = require("./lightpack");
```

## API Reference

### Connect to Device

```js
lightpack.open();
```