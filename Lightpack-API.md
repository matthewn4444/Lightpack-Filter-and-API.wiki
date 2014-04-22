This API uses dlib for sockets and standard library srd::string and std::vector classes.

API:
- [Lightpack (constructor)](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#lightpacklightpackconst-string-host-unsigned-int-port-const-vectorint-ledmap-const-string-apikey--)
- [getProfiles](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#vectorstring-lightpackgetprofiles)
- [getProfile](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#string-lightpackgetprofile)
- [getStatus](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#status-lightpackgetstatus)
- [getCountLeds](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#int-lightpackgetcountleds)
- [getAPIStatus](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#result-lightpackgetapistatus)
- [setColor](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#result-lightpacksetcolorint-n-int-r-int-g-int-b)
- [setColorToAll](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#result-lightpacksetcolortoallint-r-int-g-int-b)
- [setGamma](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#result-lightpacksetgammafloat-g)
- [setSmooth](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#result-lightpacksetsmoothint-s)
- [setBrightness](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#result-lightpacksetbrightnessint-s)
- [setProfile](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#result-lightpacksetprofilestdstring-profile)
- [lock](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#result-lightpacklock)
- [unlock](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#result-lightpackunlock)
- [turnon](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#result-lightpackturnon)
- [turnoff](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#result-lightpackturnoff)
- [connect](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#result-lightpackconnect)
- [disconnect](https://github.com/matthewn4444/Lightpack-API-Lib/wiki/Lightpack-API#void-disconnect)

Enums:
- Lightpack::RESULT 
  - OK
  - FAIL
  - BUSY
  - NOT_LOCKED
  - IDLE
- Lightpack::STATUS 
  - ON
  - OFF 
  - DEVICE_ERROR 
  - UNKNOWN

# Constructor

### ```Lightpack::Lightpack(const string& host, unsigned int port, const vector<int>& ledMap, const string& apikey = "")```

Create a Lightpack object that has the host, port, list of LEDs and the APIkey. APIkey is optional although it might not connect without it.

Notice that when this object goes out of scope, it will unlock and close the socket connection.

# Get Methods

### ```vector<string> Lightpack::getProfiles()```

Get all the profiles defined by Primatik. Each profile name is defined and returned in a vector.

### ```string Lightpack::getProfile()```

Get the current profile name used.

### ```STATUS Lightpack::getStatus()```

Returns the current status of the Lightpack backlight.

Returns:
- Lightpack::STATUS::ON
- Lightpack::STATUS::OFF
- Lightpack::STATUS::DEVICE_ERROR
- Lightpack::STATUS::UNKNOWN

### ```int Lightpack::getCountLeds()```

Returns the number of LEDs currently connected.

### ```RESULT Lightpack::getAPIStatus()```

Returns the status of the API from Prismatik

Returns:
- Lightpack::RESULT::BUSY
- Lightpack::RESULT::IDLE

# Set Methods

All below methods returns the same RESULT values:
- Lightpack::RESULT::OK
- Lightpack::RESULT::FAIL
- Lightpack::RESULT::BUSY
- Lightpack::RESULT:::NOT_LOCKED

### ```RESULT Lightpack::setColor(int n, int r, int g, int b)```

Set a particular LED to a specific color given the RGB color. 

**n** must be within the range 1-[number of LEDs]
**r,g&b** must be within the range 0-255

### ```RESULT Lightpack::setColorToAll(int r, int g, int b)```

Set all the lights (specified from the constructor) a RGB color.

**r,g&b** must be within the range 0-255

### ```RESULT Lightpack::setGamma(float g)```

Set the gamma correction for the LEDs. 

**g** must be within the range 0.01-10

### ```RESULT Lightpack::setSmooth(int s)```

Set the smoothness transition from one color to the next for the LEDs.

**s** must be within the range 0-255

### ```RESULT Lightpack::setBrightness(int s)```

Set the brightness of the LEDs.

**s** must be eithin the range 0-100

### ```RESULT Lightpack::setProfile(std::string profile)```

Set the current profile by passing its name.

# Miscellaneous Methods

### ```RESULT Lightpack::lock()```

Opens access to set-commands.

If success - suspends capture and blocking access for other clients to set-commands.

Return: 
- Lightpack::RESULT::OK
- Lightpack::RESULT::BUSY

### ```RESULT Lightpack::unlock()```

Closes access to set-commands. 

Restores device settings from the current profile, and continues the normal execution of the application.

**Note:** when the Lightpack object goes out of scope, it runs disconnect method, which will run this as well.

Return:
- Lightpack::RESULT::OK
- Lightpack::RESULT::NOT_LOCKED

### ```RESULT Lightpack::turnon()```

Turns on the backlight.

Return:
- Lightpack::RESULT::OK
- Lightpack::RESULT::FAIL
- Lightpack::RESULT::BUSY
- Lightpack::RESULT:::NOT_LOCKED

### ```RESULT Lightpack::turnoff()```

Turns off the backlight.

Return:
- Lightpack::RESULT::OK
- Lightpack::RESULT::FAIL
- Lightpack::RESULT::BUSY
- Lightpack::RESULT:::NOT_LOCKED

### ```RESULT Lightpack::connect()```

Connects to Prismatik server on the same computer so that the rest of the API commands can run.

Returns:
- Lightpack::RESULT::OK
- Lightpack::RESULT::FAIL

### ```void disconnect()```

Unlocks the client and disconnects the socket.

**Note:** when Lightpack object goes out of scope, the destructor will automatically run this function, there is no real reason to run this to close the socket.