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

`lightpack.open();`

- **Return**: true or false depending if it has connected

### Reconnect to Device

`lightpack.tryToReopenDevice();`

- **Return**: true or false depending if it has connected

### Close Devices

`lightpack.closeDevices();`

### Set single color to 1 LED

```js
lightpack.setColor(n, r, g, b);
lightpack.setColor(n, rgb);
```

- **Params:** n - which LED (0->10 or more) to set the color
- **Params:** r - red color (0->255)
- **Params:** g - red color (0->255)
- **Params:** b - red color (0->255)
- **Return:** true or false if it worked (or is connected)
- **Params:** rgb - a combination of colors as a single number, you can specify it [here]()

### Set multiple LEDs by multiple colors

`lightpack.setColors(rgbArray)`

- **Params:** rgbArray - an array of colors with the following format
  - rgb array: [r,b,g]
  - single rgb value: rgb
  - skip led: -1

- **Return:** true or false if it worked (or is connected)

#### Example

```js
lightpack.setColors([
   [255, 0, 0],    // LED 0 - Red
   -1,             // LED 1 - Skip
   [0, 255, 0],    // LED 2 - Green
   (255 | 255 & 0xFF00 | 0 & 0xFF0000) // LED 3 - Yellow
]);
```

### Set Color to All LEDs

```js
lightpack.SetColorToAll(r, g, b);
lightpack.SetColorToAll(rgb);
```

- **Params:** r - red color (0->255)
- **Params:** g - red color (0->255)
- **Params:** b - red color (0->255)
- **Return:** true or false if it worked (or is connected)
- **Params:** rgb - a combination of colors as a single number, you can specify it [here]()

### Set Smoothing

`lightpack.setSmooth(n)`

- **Params**: n - smooth value (0->255)
- **Return**: true or false if it worked (or is connected)

### Set Gamma

`lightpack.setGamma(n)`

- **Params**: n - gamma value (0.01->10.0)
- **Return**: true or false if it worked (or is connected)

### Set Brightness

`lightpack.setBrightness(n)`

- **Params**: n - brightness value (0->100)
- **Return**: true or false if it worked (or is connected)

### Set Color Depth

`lightpack.setColorDepth(n)`

- **Params**: n - depth value (0->255)
- **Return**: true or false if it worked (or is connected)

### Set Refresh Delay

`lightpack.setRefreshDelay(n)`

- **Params**: n - delay value (0->255)
- **Return**: true or false if it worked (or is connected)

### Get Number of LEDs

`lightpack.getCountLeds()`

- **Return**: multiples of 10 if connected, 0 if not

### Turn on

`lightpack.turnOn();`

### Turn off

`lightpack.turnOff();