This project uses Directshow to build a filter to take the image from the video, analyze rectangles for each LED, find the average color in each rectangle and finally push those colors to their respected LEDs.

Note that this is only compatible with **Windows**.

# Compile

Instructions for compiling this project is [here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Building-the-Source#4-build-lightpack-directshow-filter-windows).

# Add to Project

1. You must have directshow setup, there is a submodule in this project you can clone from
2. Either [register](https://github.com/matthewn4444/Lightpack-Filter-and-API/blob/master/directshow/Lightpack-filter-gui/setup-files/bats/installFilter.bat) or [include](http://www.gdcl.co.uk/2011/June/UnregisteredFilters.htm) **lightpack.ax** into your project.
3. You can ONLY **use this filter once per graph** because there is only one set of lightpack devices, you can include it in your projects like so

```cpp
// {188fb505-04ff-4257-9bdb-3ff431852f99}
static const GUID CLSID_Lightpack =
{ 0x188fb505, 0x04ff, 0x4257, { 0x9b, 0xdb, 0x3f, 0xf4, 0x31, 0x85, 0x2f, 0x99 } };

// [...]

CComPtr<IBaseFilter> pLightpack;
pLightpack.CoCreateInstance(CLSID_Lightpack));
mpGraph->AddFilter(pLightpack, L"Lightpack Filter");

// [...]
```