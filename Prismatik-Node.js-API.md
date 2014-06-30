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
- [prismatik.connect(fn, opts)](#prismatikconnectfn-opts)
- [prismatik.getCountLeds(fn)]()
- [prismatik.getProfiles(fn)]()
- [prismatik.getProfile(fn)]()
- [prismatik.getStatus(fn)]()
- [prismatik.getAPIStatus(fn)]()
- [prismatik.setProfile(name, fn)]()
- [prismatik.setGamma(n, fn)]()
- [prismatik.setSmooth(n, fn)]()
- [prismatik.setBrightness(n, fn)]()

### `prismatik.connect(fn, opts)`

- **Params:** fn - callback function
- **Params:** _[optional]_ opts - object with any of the following keys
   - _host_: specifies which host to connect to Prismatik (default is localhost, 127.0.0.1)
   - _port_: port specified in Prismatik application (default is 3636)
   - _apikey_: if Prismatik specifies for an API key, then you have to match it
- **Callback:** first argument is if socket has successfully connected to Prismatik

Connects to Prismatik with the options specified. If no options specified, it will use the defaults. The callback is triggered after connection or timeout with the first argument as a boolean to see if it connected or not. This does not mean that Lightpack has connected. Normally you [lock]() after calling this or else no other commands will work.

### `prismatik.getCountLeds(fn)`

- **Params:** fn - callback function
- **Callback:** first argument is a number multiples of 10 if connected, 0 if not

Returns the number of LEDs this API is connected to.

### `prismatik.getProfiles(fn)`

- **Callback:** first argument is an array of profile names (strings) made using Prismatik

### `prismatik.getProfile(fn)`

- **Callback:** first argument is the current Prismatik's profile name (a string)

### `prismatik.getStatus(fn)`

- **Callback:** first argument is one of the following
   - "status:on"
   - "status:off"
   - "status:device error"
   - "status:unknown" 

Gets the status of what Prismatik is currently doing with this socket.

### `prismatik.getAPIStatus(fn)`

- **Callback:** first argument is one of the following
   - "statusapi:busy"
   - "statusapi:idle" 

Gets the status of the API.

### `prismatik.setProfile(name, fn)`

- **Params:** name - string name of an existing profile from Prismatik
- **Callback:** first argument is either true or false if it worked or not

Changes the current profile set in Prismatik.

### `prismatik.setGamma(n, fn)`

- **Params:** n - set the gamma value from 0.01 to 10.0 (default is 2.2)
- **Callback:** first argument is either true or false if it worked or not

### `prismatik.setSmooth(n, fn)`

- **Params:** n - set the smooth value from 0 to 255
- **Callback:** first argument is either true or false if it worked or not

### `prismatik.setBrightness(n, fn)`

- **Params:** n - set the brightness value from 0 to 100
- **Callback:** first argument is either true or false if it worked or not