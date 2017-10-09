# This page is under construction.
So you should NOT refer the following contents.

# Requirements
* [dlib](http://dlib.net/)
  * dlib includes [libjpeg](http://www.ijg.org/), [libpng](http://libpng.org/pub/png/libpng.html) and [zlib](https://zlib.net/)
* [giflib](http://giflib.sourceforge.net/)
* [CMake](https://cmake.org/)
  * 3.0 or higher
  * If you do not want to add CMake path to environment variable, you must type fullpath of CMake when build library.
* [.NET Core 2.0](https://www.microsoft.com/net/core)
# How to build dlib
DlibDotNet.Native requires libdlib.a. You can refer [official page](http://dlib.net/compile.html)

# How to build DlibDotNet.Native
## Preparations
1. Clone Dlib.Net repository to any directory
1. Download dlib package from [officail site](http://dlib.net/)
1. Download giflib package from [dowload page](https://sourceforge.net/projects/giflib/)
1. Extract dlib and giflib files to any directory
1. Add the following environment variable to system
   * DLIB_PATH
     * Ex. /usr/local/bin/DLib/19.7
     * You must NOT include dlib directory. You should use **/usr/local/bin/DLib/19.7**  rather than **D:/Works/Lib/DLib/19.7/dlib**
   * GIFLIB_PATH
     * Ex. /usr/local/bin/giflib/5.1.4
1. Install libX11-devel for some environmental
   * The following command for RHEL and Fedora
```
sudo yum install libX11-devel /y
```
## Build
1. Open **DlibDotNet/src/DlibDotNet.Native** in console
1. Type the following code in a console:
```
mkdir build
cd build
cmake -G ..
```
3. Type the following code in a console:
```
cmake --build . --config Release
```
Or
```
cmake --build . --config Debug
```
4. libDlibDotNet.Native.so will be in **build**

# How to build DlibDotNet
## Preparations
1. Install .NET Core 2.0 by following the [official page](https://www.microsoft.com/net/core)
## Build
1. Open **DlibDotNet/src/DlibDotNet.Native** in console
1. Type the following code in a console:
```
dotnet build -c Release
```
Or
```
dotnet build -c Debug
```