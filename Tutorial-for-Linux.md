# Requirements
* [dlib](http://dlib.net/)
  * 19.8 or higher
    * Old version can NOT use!!
  * dlib includes [libjpeg](http://www.ijg.org/), [libpng](http://libpng.org/pub/png/libpng.html) and [zlib](https://zlib.net/)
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
1. Extract dlib file to any directory
1. Install libX11-devel for some environmental
#### RHEL and Fedora
```
sudo yum install libX11-devel /y
```
#### Ubuntu and debian
```
sudo apt-get install libx11-dev
```
## Build
1. Open **DlibDotNet/src/DlibDotNet.Native** in console
1. Type the following code in a console:
```
mkdir build
cd build
cmake -DDLIB_PATH=/Users/<UserName>/Work/Lib/DLib/19.8 ..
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

# How to use DlibDotNet?

For now dotnet command does NOT support specify any executable directory.
So please refer the following code in a console:
```
dotnet restore
dotnet msbuild /p:Configuration=ReleaseLinux
mkdir -p bin/Release/netcoreapp2.0
mv bin/ReleaseLinux/netcoreapp2.0/* bin/Release/netcoreapp2.0
cp ../../src/DlibDotNet.Native/build/libDlibDotNet.Native.so bin/Release/netcoreapp2.0/
dotnet run --configuration Release --no-build
```
