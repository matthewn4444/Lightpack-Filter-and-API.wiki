This is the cross-platform C++ API to speak to Lightpack either directly or through Prismatik.

# Contents

- LedBase
- Lightpack Device
- Prismatik
- Other Classes
  - Rect
  - Led

# Add to Project

To add this to your project, you need to [compile the API](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Building-the-Source#2-build-lightpack-c-api).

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

## LedBase

This is a base class 

## Lightpack Device



## Prismatik