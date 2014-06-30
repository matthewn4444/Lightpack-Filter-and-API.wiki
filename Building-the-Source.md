# Contents

To build one of the following, you must do everything above it since it will be dependent on it.

1. [Getting the Source](#1-getting-the-source)
2. [Build Lightpack C++ API](#2-build-lightpack-c-api)
3. [Build Lightpack Directshow filter](#3-build-lightpack-nodejs-extension)
4. [Build Lightpack Node.js extension](#4-build-lightpack-directshow-filter-windows)
5. Build Application mutex Node.js extension
6. Build the Lightpack filter interface
7. Build the installer file

## 1. Getting the Source

Download Git and clone the repo

```git clone git@github.com:matthewn4444/Lightpack-Filter-and-API.git```

## 2. Build Lightpack C++ API

### Windows

1. Go to the folder of the repo
2. Run **Lightpack.sln** inside Visual Studio (2013)
3. Build project **LightpackAPI**
4. [Optional] you can build the **Test** project to test that Lightpack works (after plugging the USB in)

To use this in your project follow instructions [here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Adding-Lightpack-API-to-your-Project#windows)

### Mac & Linux

There isn't a make file but I assume since the libraries are cross-platform, this project should compile to Linux and Mac.

## 3. Build Lightpack Node.js extension

### Windows

1. Change folders to **nodejs/lightpack**
2. Install [Cygwin-bash](https://www.cygwin.com/) or [Git-bash](http://git-scm.com/downloads)
3. Run **configure-win.sh** (only works if you have bash installed)
4. Change folders to **vs13/**
5. Open **lightpack.sln** in Visual Studio 2013
6. Change the build to **Release** (debug will NOT work)
7. Build the project and **lightpack.node** will be inside **<root>/Release** folder

### Mac & Linux

1. Change folders to **nodejs/lightpack**
2. Run `$ nw-gyp configure --target=0.9.2` (change target with other versions of Node-webkit)
3. You should have a MakeFile, you will need to add dependencies to Lightpack C++ API (TODO)
4. Run `nw-gyp build` to build the extension

To use this in your project follow instructions [here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Adding-Lightpack-API-to-your-Project#lightpack-nodejs-api)

# 4. Build Lightpack Directshow filter (Windows)

1. You must have Directshow installed on your computer, if not install it [here](http://www.microsoft.com/en-us/download/details.aspx?id=8279), the Windows SDK 7.1 installer
2. Add Directshow to your environment variables with the key **DIRECTSHOW_HOME** on the folder **(SDK samples root)\DirectShow** in Program Files ![directshow](http://i.imgur.com/sV6Ptic.png)

3. Open **Lightpack.sln** in Visual Studio 2013 from root folder of repo
4. You must have Directshow and the environment variables set from step 2 or else this will not compile
5. Change build to **Release**
6. Build **Lightpack-filter** project and the **lightpack.ax** file should be in **<root>/Release**

To use this in your project follow instructions [here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Adding-Lightpack-API-to-your-Project#directshow-filter)