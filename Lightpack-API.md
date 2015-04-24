This is the cross-platform C++ API to speak to Lightpack either directly or through Prismatik.

# Add to Project

To add this to your project, you need to [compile the API](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Building-the-Source#2-build-lightpack-c-api) first.

## Windows

1. Open Visual Studio (2013) with your project
2. Right-click your project and click **Properties**
3. Go to **VC++ Directories**
4. In _Include Directories_, include the **/include** folder
5. In _Library Directories_, put the **/libs** folder (assuming you already built the API)
6. Go to **Linker->Input**
7. In _Additional Dependencies_, put **lightpack.lib** for _Release_ and **lightpackd.lib** for _Debug_
8. Press ok and you can code now

## Mac & Linux

TODO

# API Reference

- Lightpack Macros
   - [#define MAKE_RGB(r,g,b)](#define-make_rgbrgb)
   - [#define GET_RED(n)](#define-get_redn)
   - [#define GET_GREEN(n)](#define-get_greenn)
   - [#define GET_BLUE(n)](#define-get_bluen)
- Lightpack Namespace
   - [typedef int RGBCOLOR](#typedef-int-rgbcolor)
   - [static const unsigned int DefaultBrightness](#static-const-unsigned-int-defaultbrightness)
   - [static const unsigned int DefaultSmooth](#static-const-unsigned-int-defaultsmooth)
   - [static const double DefaultGamma](#static-const-double-defaultgamma)  
- LedBase
   - [size_t getCountLeds()](#size_t-getcountleds)
   - [RESULT setColor(int n, int r, int g, int b)](#result-setcolorint-n-int-r-int-g-int-b)
   - [RESULT setColor(int n, RGBCOLOR color)](#result-setcolorint-n-rgbcolor-color)
   - [RESULT setColors(std::vector<RGBCOLOR>& colors)](#result-setcolorsstdvectorrgbcolor-colors)
   - [RESULT setColors(const RGBCOLOR* colors, size_t length)](#result-setcolorsconst-rgbcolor-colors-size_t-length)
   - [RESULT setColorToAll(int red, int green, int blue)](#result-setcolortoallint-red-int-green-int-blue)
   - [RESULT setColorToAll(RGBCOLOR color)](#result-setcolortoallrgbcolor-color)
   - [RESULT setGamma(double value)](#result-setgammadouble-value)
   - [RESULT setBrightness(int value)](#result-setbrightnessint-value)
   - [RESULT setSmooth(int value)](#result-setsmoothint-value)
   - [RESULT turnOn()](#result-turnon)
   - [RESULT turnOff()](#result-turnoff)
- LedDevice (Lightpack device class)
   - [static const unsigned int LedsPerDevice](#static-const-unsigned-int-ledsperdevice)
   - [LedDevice()](#leddevice-1)
   - [bool open()](#bool-open)
   - [bool tryToReopenDevice()](#bool-trytoreopendevice)
   - [void closeDevices()](#void-closedevices)
   - [bool setColorDepth(int value)](#bool-setcolordepthint-value)
   - [bool setRefreshDelay(int value)](#bool-setrefreshdelayint-value)
- PrismatikClient
   - [STATUS (Enum)](#status-enum)
   - [PrismatikClient()](#prismatikclient-1)
   - [std::vector&lt;std::string&gt; getProfiles()](#stdvectorstdstring-getprofiles)
   - [std::string getProfile()](#stdstring-getprofile)
   - [STATUS getStatus()](#status-getstatus)
   - [RESULT connect(const std::string& host, unsigned int port, const std::vector<int>& ledMap, const std::string& apikey = "")](#result-connectconst-stdstring-host-unsigned-int-port-const-stdvectorint-ledmap-const-stdstring-apikey--)
   - [RESULT setProfile(std::string profile)](#result-setprofilestdstring-profile)
   - [RESULT lock()](#result-lock)
   - [RESULT unlock()](#result-unlock)
   - [void disconnect()](#void-disconnect)
   - [bool loadLedInformation(std::string profileName)](#bool-loadledinformationstdstring-profilename)
   - [inline const Led& getLedInfo(int i)](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Lightpack-API#inline-const-led-getledinfoint-i)
- Other Classes
  - [Rect Class](#rect-class)
    - [Rect()](#rect)
    - [Rect(int x, int y, int width, int height)](#rectint-x-int-y-int-width-int-height)
    - [inline int area()](#inline-int-area)
  - [Led Class](#led-class)
    - [Led()](#led)
    - [Led(int id, Rect rect, bool enabled = true)](#ledint-id-rect-rect-bool-enabled--true)
  - [RESULT (Enum)](#result-enum)

## Lightpack Macros

### `#define MAKE_RGB(r,g,b)`

- **Params**: r - red value
- **Params**: g - green value
- **Params**: b - blue value

```cpp
// Code snippet
((Lightpack::RGBCOLOR)(unsigned char)(r)|((unsigned char)(g)<<8)|((unsigned char)(b)<<16))
```

### `#define GET_RED(n)`

- **Params**: n - a [RGBCOLOR](#typedef-int-rgbcolor) value, gets the red part

### `#define GET_GREEN(n)`

- **Params**: n - a [RGBCOLOR](#typedef-int-rgbcolor) value, gets the green part

### `#define GET_BLUE(n)`

- **Params**: n - a [RGBCOLOR](#typedef-int-rgbcolor) value, gets the blue part

## Lightpack Namespace

### `typedef int RGBCOLOR`

Compresses RGB data (each 8bit) into one 32bit integer. Use MAKE_RGB macro, go [here](#define-make_rgbrgb)

### `static const unsigned int DefaultBrightness`

Value = 100

### `static const unsigned int DefaultSmooth`

Value = 255

### `static const double DefaultGamma`

Value = 2.2

## LedBase

This is a base class for Lightpack device Class and PrismatikClient. You can inherit this class and implement the virtual members to be used in the API.

### `size_t getCountLeds()`

- **Return**: number of LEDs connected to the API

### `RESULT setColor(int n, int r, int g, int b)`

- **Params:** n - which LED (0->10 or more) to set the color
- **Params:** r - red color (0->255)
- **Params:** g - red color (0->255)
- **Params:** b - red color (0->255)
- **Return:** [RESULT](#result-enum)

Sets a color of one LED.

### `RESULT setColor(int n, RGBCOLOR color)`

- **Params:** n - which LED (0->10 or more) to set the color
- **Params:** [RGBCOLOR](#typedef-int-rgbcolor)
- **Return:** [RESULT](#result-enum)

Sets a color of one LED.

### `RESULT setColors(std::vector<RGBCOLOR>& colors)`

- **Params:** colors - List of [RGBCOLOR](#typedef-int-rgbcolor) colors
- **Return:** [RESULT](#result-enum)

Sets colors with an array.

### `RESULT setColors(const RGBCOLOR* colors, size_t length)`

- **Params:** colors - List of [RGBCOLOR](#typedef-int-rgbcolor) colors
- **Params:** length - number of items in array
- **Return:** [RESULT](#result-enum)

Sets colors with an array.

### `RESULT setColorToAll(int red, int green, int blue)`

- **Params:** red - red color (0->255)
- **Params:** green - red color (0->255)
- **Params:** blue - red color (0->255)
- **Return:** [RESULT](#result-enum)

Sets a color to all LEDs.

### `RESULT setColorToAll(RGBCOLOR color)`

- **Params:** [RGBCOLOR](#typedef-int-rgbcolor)
- **Return:** [RESULT](#result-enum)

Sets a color to all LEDs.

### `RESULT setGamma(double value)`

- **Params:** value - gamma value [0.01, 10.0], default is 2.2
- **Return:** [RESULT](#result-enum)

### `RESULT setBrightness(int value)`

- **Params:** value - brightness value [0-100]
- **Return:** [RESULT](#result-enum)

### `RESULT setSmooth(int value)`

- **Params:** value - smooth value [0-100]
- **Return:** [RESULT](#result-enum)

### `RESULT turnOn()`

- **Return:** [RESULT](#result-enum)

Turns on the LEDs.

### `RESULT turnOff()`

- **Return:** [RESULT](#result-enum)

Turns off the LEDs.

## LedDevice

This class inherits [LedBase](#ledbase), all its functions are also available

### `static const unsigned int LedsPerDevice`

Value = 10;

10 LEDs per device.

### `LedDevice()`

Default Constructor

### `bool open()`

- **Return**: whether the device connected to the API or not

Connects the API to the devices. This is needed to run any other methods of this class.

### `bool tryToReopenDevice()`

- **Return**: whether the device connected to the API or not

Reconnects the API to the devices. You can use this in a thread and check differences in led count to detect when a Lightpack module has been connected or disconnected.

### `void closeDevices()`

Disconnects this API to the devices.

### `bool setColorDepth(int value)`

- **Params**: value - depth value
- **Return**: whether this call worked, if false, device has disconnected

### `bool setRefreshDelay(int value)`

- **Params**: value - refresh value, default is 0
- **Return**: whether this call worked, if false, device has disconnected

## PrismatikClient

This class inherits [LedBase](#ledbase), all its functions are also available

### `STATUS (Enum)`

- ON
- OFF
- DEVICE_ERROR
- UNKNOWN

Describes the status of the lightpack device.

### `PrismatikClient()`

Default Constructor

### `std::vector<std::string> getProfiles()`

- **Return**: returns a vector of strings of profile names

Gets all the profile names created in Prismatik.

### `std::string getProfile()`

- **Return**: get the current profile name

### `STATUS getStatus()`

- **Return**: [STATUS](#status-enum)

Gets the current status of the lightpack device

### `RESULT getAPIStatus()`

- **Return:** [RESULT](#result-enum)

Gets Prismatik's status, whether it is busy or not.

### `RESULT connect(const std::string& host, unsigned int port, const std::vector<int>& ledMap, const std::string& apikey = "")`

- **Params**: host - host of Prismatik, default is 127.0.0.1
- **Params**: port - port of Prismatik, default is 3636
- **Params**: ledMap - if your leds are not in order, you can specify it in the new order otherwise you can leave this blank (with `{}`)
- **Params**: _[optional]_ apikey - if Prismatik needs an apikey, then put it here
- **Return:** [RESULT](#result-enum)

Connects to via sockets to Prismatik. It will fail when something else is connected to Prismatik.

### `RESULT setProfile(std::string profile)`

- **Params**: profile - change Prismatik's current profile if it exists
- **Return:** [RESULT](#result-enum)

### `RESULT lock()`

- **Return:** [RESULT](#result-enum)

After [connecting](#result-connectconst-stdstring-host-unsigned-int-port-const-stdvectorint-ledmap-const-stdstring-apikey--), you should lock so you can use any methods in this class.

### `RESULT unlock()`

- **Return:** [RESULT](#result-enum)

You can unlock from Prismatik. You don't need to use this to [disconnect](#void-disconnect), disconnect will unlock.

### `void disconnect()`

Disconnects from Prismatik. This will also unlock. You don't need to do this when PrismatikClient is about to go out of scope, it will disconnect.

### `bool loadLedInformation(std::string profileName)`

- **Params**: profile - change Prismatik's current profile if it exists
- **Return:** true or false whether it was able to read the settings.ini file

This will load all the LED information from the settings.ini file from your home directory. Later you can use [getLedInfo](#inline-const-led-getledinfoint-i) to get information about each LED.

### `inline const Led& getLedInfo(int i)`

- **Params**: i - get information about a specific LED
- **Return:** [Led](#led-class)

Gets the information about a specific LED, you need to run [loadLedInformation](#bool-loadledinformationstdstring-profilename) before calling this.

## Other Classes

### Rect Class

#### `Rect()`

Default Constructor

#### `Rect(int x, int y, int width, int height)`

- **Params**: x - x position of rectangle
- **Params**: y - y position of rectangle
- **Params**: width - width of rectangle
- **Params**: height - height of rectangle

#### `inline int area()`

- **Return:** gets the area (width x height)

### Led Class

This class is for the Prismatik ini file in the home directory.

#### `Led()`

Default Constructor

#### `Led(int id, Rect rect, bool enabled = true)`

- **Params**: id - id of LED (usually the position of the LED + 1)
- **Params**: rect - rectangle space for each LED
- **Params**: _[optional]_ enabled - specifies if this LED is enabled

### RESULT (Enum)

- OK
- FAIL
- BUSY
- NOT_LOCKED
- IDLE

Various returns from various functions similar to [https://gist.github.com/brunql/1391642](https://gist.github.com/brunql/1391642).