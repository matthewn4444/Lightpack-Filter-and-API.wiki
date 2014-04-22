This API uses dlib for sockets and standard library srd::string and std::vector classes.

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

- STATUS::ON
- STATUS::OFF
- STATUS::DEVICE_ERROR
- STATUS::UNKNOWN

