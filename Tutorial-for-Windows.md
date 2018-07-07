# Requirements
* [dlib](http://dlib.net/)
  * 19.8 or higher
    * Old version can NOT use!!
  * dlib includes [libjpeg](http://www.ijg.org/), [libpng](http://libpng.org/pub/png/libpng.html) and [zlib](https://zlib.net/)
* [CMake](https://cmake.org/)
  * 3.0 or higher
  * If you do not want to add CMake path to environment variable, you must type fullpath of CMake when build library.
* Visual Studio
  * Recommended 2017
* [.NET Core 2.0](https://www.microsoft.com/net/core)

# How to build DlibDotNet.Native
## Preparations
1. Clone Dlib.Net repository to any directory
1. Download dlib package from [officail site](http://dlib.net/)
1. Extract dlib file to any directory

## Build
1. Open **DlibDotNet\src\DlibDotNet.Native** in command prompt
1. Type the following code in a console:
```
mkdir build
cd build
cmake -G "Visual Studio 15 2017 Win64" ^
      -DDLIB_PATH=D:/Works/Lib/DLib/19.8 ^
      ..
```
3. Type the following code in a console:
```
cmake --build . --config Release
```
Or
```
cmake --build . --config Debug
```
6. Binary files will be in **build\Release** or **build\Debug**

# How to build DlibDotNet.Native.Dnn
## Preparations
1. Clone Dlib.Net repository to any directory
1. Download dlib package from [officail site](http://dlib.net/)
1. Extract dlib file to any directory

## Build
1. Open **DlibDotNet\src\DlibDotNet.Native.Dnn** in command prompt
1. Type the following code in a console:
```
mkdir build
cd build
cmake -G "Visual Studio 15 2017 Win64" -T host=x64 ^
      -DDLIB_PATH=D:/Works/Lib/DLib/19.8 ^
      ..
```
3. Type the following code in a console:
```
cmake --build . --config Release
```
Or
```
cmake --build . --config Debug
```
6. Binary files will be in **build\Release** or **build\Debug**

# How to build DlibDotNet by Visual Studio
## Preparations
1. Refer Prerequisites for .NET Core on Windows](https://docs.microsoft.com/en-us/dotnet/core/windows-prerequisites?tabs=netcore2x)
## Build
1. Open **DlibDotNet\DlibDotNet.sln** in Visual Studio
1. Do build command for DlibDotNet project

# How to build DlibDotNet by Command Line
## Preparations
1. Install .NET Core 2.0 by following the [official page](https://www.microsoft.com/net/core)
## Build
1. Open **DlibDotNet\src\DlibDotNet** in console
1. Type the following code in a console:
```
dotnet build -c Release
```
Or
```
dotnet build -c Debug
```