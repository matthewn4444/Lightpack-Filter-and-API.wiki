You can interface with the Lightpack device using Node.js using this C++ wrapper extension. 

Note that this only compatible with **Node-webkit applications.**

## Compile

Instructions for compiling this project is [here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Building-the-Source#2-build-lightpack-nodejs-extension).

## Add to Project

To add this to your project, you need **lightpack.node** to your project and you need to reference it as usual with require.

```js
var lightpack = require("./lightpack");
```

## API Reference

### Overview

You can connect to multiple Lightpack devices (usually has 10 LEDs per device) using this API. This extension is just a C++ wrapper for Node-webkit. Normal can be seen in the following example

```js
var lightpack = require("./lightpack");

// Connect to device
if (!lightpack.open()) {
   console.log("Cannot connect to Lightpack!");
} else {
   console.log(lightpack.getCountLeds());   // Each device is 10 LEDs
   lightpack.setBrightness(100);
   lightpack.setColorsToAll(255, 0, 0);     // Red to all LEDs
}
```

#### API List
- [lightpack.open()](#lightpackopen)
- [lightpack.tryToReopenDevice()](#lightpacktrytoreopendevice)
- [lightpack.closeDevices()](#lightpackclosedevices)
- [lightpack.setColor(n, r, g, b)](#lightpacksetcolorn-r-g-b)
- [lightpack.setColors(rgbArray)](#lightpacksetcolorsrgbarray)
- [lightpack.SetColorToAll(r, g, b)](#lightpacksetcolortoallr-g-b)
- [lightpack.setSmooth(n)](#lightpacksetsmoothn)
- [lightpack.setGamma(n)](#lightpacksetgamman)
- [lightpack.setBrightness(n)](#lightpacksetbrightnessn)
- [lightpack.setColorDepth(n)](#lightpacksetcolordepthn)
- [lightpack.setRefreshDelay(n)](#lightpacksetrefreshdelayn)
- [lightpack.getCountLeds()](#lightpackgetcountleds)
- [lightpack.turnOn()](#lightpackturnon)
- [lightpack.turnOff()](#lightpackturnoff)

### `lightpack.open();`

- **Return**: true or false depending if it has connected

Connects to all Lightpack devices connected through USB. Need to make sure this works before trying other methods.

### `lightpack.tryToReopenDevice();`

- **Return**: true or false depending if it has connected

If connected or not, this will re-establish the connection to Lightpack devices.

### `lightpack.closeDevices();`

This will disconnect all Lightpack from this API.

### `lightpack.setColor(n, r, g, b);`

```js
// Alternatively:
lightpack.setColor(n, rgb);
```
- **Params:** n - which LED (0->10 or more) to set the color
- **Params:** r - red color (0->255)
- **Params:** g - red color (0->255)
- **Params:** b - red color (0->255)
- **Return:** true or false if it worked (or is connected)
- **Params:** rgb - a combination of colors as a single number, you can specify it [here]()

This will set a color to one LED.

### `lightpack.setColors(rgbArray)`

- **Params:** rgbArray - an array of colors with the following format
  - rgb array: [r,b,g]
  - single rgb value: rgb
  - skip led: -1

- **Return:** true or false if it worked (or is connected)

This will set colors to multiple LEDs given a list of colors. Since this is slightly complicated to use, view the example below:

#### Example

```js
lightpack.setColors([
   [255, 0, 0],    // LED 0 - Red
   -1,             // LED 1 - Skip
   [0, 255, 0],    // LED 2 - Green
   (255 | 255 & 0xFF00 | 0 & 0xFF0000) // LED 3 - Yellow
]);
```

### `lightpack.SetColorToAll(r, g, b);`

```js
// Alternatively:
lightpack.SetColorToAll(rgb);
```

- **Params:** r - red color (0->255)
- **Params:** g - red color (0->255)
- **Params:** b - red color (0->255)
- **Return:** true or false if it worked (or is connected)
- **Params:** rgb - a combination of colors as a single number, you can specify it [here]()

This sets a color to all the LEDs

### `lightpack.setSmooth(n)`

- **Params**: n - smooth value (0->255)
- **Return**: true or false if it worked (or is connected)

Set the transition smoothness where 0 is immediate and 255 is very slow. Usually 20-50 is a good range of quickness.

### `lightpack.setGamma(n)`

- **Params**: n - gamma value (0.01->10.0)
- **Return**: true or false if it worked (or is connected)

Set the gamma of the lights. Default is usually 2.2. Less than 2.2 will make it more white and larger will make it more saturated.

### `lightpack.setBrightness(n)`

- **Params**: n - brightness value (0->100)
- **Return**: true or false if it worked (or is connected)

Set the brightness of the lights where 0 is off and 100 is the brightest.

### `lightpack.setColorDepth(n)`

- **Params**: n - depth value (0->255)
- **Return**: true or false if it worked (or is connected)

Sets the color depth.

### `lightpack.setRefreshDelay(n)`

- **Params**: n - delay value (0->255)
- **Return**: true or false if it worked (or is connected)

Sets the refresh delay. Default is 0.

### `lightpack.getCountLeds()`

- **Return**: multiples of 10 if connected, 0 if not

Returns the number of LEDs this API is connected to.

### `lightpack.turnOn();`

Turns on the LEDs.

### `lightpack.turnOff();`

Turns off the LEDs.