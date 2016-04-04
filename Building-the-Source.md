**OUTDATED, CURRENTLY BEING UPDATED**

# Contents

Two different ways to build the entire project
1. Must be on Windows, you can run the python script to build everything
2. Build each part individually

## Prerequisites

1. Install [Visual Studio 2013 Community Edition](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)
2. Install [Git bash](http://git-scm.com/downloads) or [Cygwin Bash](http://cygwin.com/install.html)
3. Install [Node.js](https://nodejs.org/)
4. Install [Python 2.7.3](https://www.python.org/download/releases/2.7.3/)
5. Install [Directshow from Microsoft](http://www.microsoft.com/en-us/download/details.aspx?id=8279)

## Single Build Script

## Building Individually

To build one of the following, you must do everything above it since it will be dependent on it.

1. [Getting the Source](#1-getting-the-source)
2. [Build Lightpack C++ API](#2-build-lightpack-c-api)
3. [Build Lightpack Directshow filter](#3-build-lightpack-nodejs-extension)
4. [Build Lightpack Node.js extension](#4-build-lightpack-directshow-filter-windows)
5. [Build Application mutex Node.js extension](#5-build-application-mutex-nodejs-extension-windows)
6. [Build the Lightpack filter interface](#6-build-the-lightpack-filter-interface-windows)
7. [Build the installer file](#7-build-the-installer-file)

### 1. Getting the Source

Download Git and clone the repo

```git clone --recursive https://github.com/matthewn4444/Lightpack-Filter-and-API.git```

- this will also clone ***dlib*** thirdparty library

### 2. Build Lightpack C++ API

#### Windows

1. Go to the folder of the repo
2. Run **Lightpack.sln** inside Visual Studio (2013)
3. Build project **LightpackAPI**
4. [Optional] you can build the **Test** project to test that Lightpack works (after plugging the USB in)

To use this in your project follow instructions [here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Lightpack-API#add-to-project)

#### Mac & Linux

There isn't a make file but I assume since the libraries are cross-platform, this project should compile to Linux and Mac.

### 3. Build Lightpack Node.js extension

#### Windows

1. Change folders to **nodejs/lightpack**
2. Install [nw-gyp](https://github.com/nwjs/nw-gyp) (with node), also needs Python 2.7.3 (read their instructions)
2. Install [Git-bash](http://git-scm.com/downloads)
3. Run **configure-win.sh** (only works if you have bash installed)
4. Change folders to **vs/**
5. Open **lightpack.sln** in Visual Studio 2013
6. Change the build to **Release** (debug will NOT work)
7. Build the project and **lightpack.node** will be inside **<root>/Release** folder

#### Mac & Linux

1. Change folders to **nodejs/lightpack**
2. Install [nw-gyp](https://github.com/nwjs/nw-gyp), also needs Python 2.7.3 (read their instructions)
2. Run `$ nw-gyp configure --target=0.9.2` (change target with other versions of Node-webkit)
3. You should have a MakeFile, you will need to add dependencies to Lightpack C++ API (TODO)
4. Run `nw-gyp build` to build the extension

To use this in your project follow instructions [here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Lightpack-Node.js-Extension)

### 4. Build Lightpack Directshow filter (Windows)

1. You must have Directshow installed on your computer, if not install it [here](http://www.microsoft.com/en-us/download/details.aspx?id=8279), the Windows SDK 7.1 installer
2. Add Directshow to your environment variables with the key **DIRECTSHOW_HOME** on the folder **(SDK samples root)\DirectShow** in Program Files ![directshow](http://i.imgur.com/sV6Ptic.png)

3. Open **Lightpack.sln** in Visual Studio 2013 from root folder of repo
4. You must have Directshow and the environment variables set from step 2 or else this will not compile
5. Change build to **Release** (Debug is very slow)
6. Build **Lightpack-filter** project and the **lightpack.ax** file should be in **<root>/Release**
6. Build **Lightpack-filter** project for x64 by selecting the platform from visual studio and the **lightpack64.ax** file should be in **<root>/Release**

To use this in your project follow instructions [here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Directshow-Lightpack-Filter)

### 5. Build Application mutex Node.js extension (Windows)

This uses `CreateMutex("Name")` (documentation [here](http://msdn.microsoft.com/en-ca/library/windows/desktop/ms682411%28v=vs.85%29.aspx)) for Node.js so that other applications can tell if a Node-webkit application is running by checking the global mutex. This only works on Windows because the API is for Windows.

1. Open folder **<root>/nodejs/app-mutex/**
2. Install [nw-gyp](https://github.com/nwjs/nw-gyp), also needs Python 2.7.3 (read their instructions)
3. Run `configure-win.sh`
4. Change folder to **/vs**
5. Run **app-mutex.sln**
6. Change the Build to **Release**
7. Build the project and **app-mutex.node** will be in **<root>/Release**

To use this in your project follow instructions [here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/App-Mutex-%28Nodejs-extension%29)

### 6. Build the Lightpack filter interface (Windows)

Assuming all of the above is built correctly, you can now build the interface.

1. Download the Node-webkit prebuild libraries [here](https://github.com/rogerwang/node-webkit) for Windows 32bit (I used version [0.8.6](http://dl.node-webkit.org/v0.8.6/node-webkit-v0.8.6-win-ia32.zip))
2. Create a folder in **<root>/nodejs/** called **nw-binaries** and extract all the items from step 1 to this folder
3. Make sure [Node.js](http://nodejs.org/) is installed
4. Change folder **<root>/directshow/Lightpack-filter-gui/**
5. Run **dependencies.bat** to download node.js dependencies
6. Run **build_all.bat**
7. You can run **run.bat** instead to run the application
8. Change folders to **<root>/Release** to find all the files and **lightpack-filter.zip** file

You can run the GUI by running **nw.exe**. 

### 7. Build the installer file

1. Download **Inno Setup** installer [here](http://www.jrsoftware.org/isdl.php)
2. Run **build_all.bat** and ***setup.exe*** will be in the **<root>/Release** folder