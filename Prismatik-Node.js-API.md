This is not a full feature API that Prismatik provides from their [Github](https://gist.github.com/brunql/1391642). This API wraps a socket client to their application.

The file is located here: [prismatik-client.js](https://github.com/matthewn4444/Lightpack-Filter-and-API/blob/master/directshow/Lightpack-filter-gui/node_modules/lightpack/prismatik-client.js)

This should be cross-platform (using only Node.js methods).

## Add to Project

To add this to your project, you need **prismatik-client.js** to your project and you need to reference it as usual with require.

```js
var prismatik = require("./prismatik-client");
```