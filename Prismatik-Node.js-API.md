This is not a full feature API that Prismatik provides from their [Github](https://gist.github.com/brunql/1391642).

The file is located here: [prismatik-client.js](https://github.com/matthewn4444/Lightpack-Filter-and-API/blob/master/directshow/Lightpack-filter-gui/node_modules/lightpack/prismatik-client.js)

This should be cross-platform (using only Node.js methods).

## Add to Project

To add this to your project, you need **prismatik-client.js** to your project and you need to reference it as usual with require.

```js
var prismatik = require("./prismatik-client");
```

## API Reference

### Overview

You can interface with Prismatik (when it is running). This API wraps a socket client to their application.

```js
var prismatik = require("./prismatik-client");

// Connect to Prismatik
var options = {
   host: "127.0.0.1",  // Localhost
   port: 3636          // Default Prismatik port
};
prismatik.connect(function(isConnected) {
   if (isConnected) {
      prismatik.lock(function(success) {
         if (success) {
            prismatik.setBrightness(100);
            prismatik.setColorToAll(255, 255, 0);    // Set all LEDs' colors to yellow
         } else {
            console.log("Could not lock, something else has already connected.");
            prismatik.disconnect();
         }
      });
   } else {
      console.log("Failed to connect to Prismatik");
   }
}, options);
```

### API List
- [prismatik.connect(fn, opts);](a)

### `prismatik.connect(fn, opts);`


