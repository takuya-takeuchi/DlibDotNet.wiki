# Requirements
* [dlib](http://dlib.net/)
  * 19.7 or higher
    * Old version can NOT use!!
  * dlib includes [libjpeg](http://www.ijg.org/), [libpng](http://libpng.org/pub/png/libpng.html) and [zlib](https://zlib.net/)
* [giflib](http://giflib.sourceforge.net/)
* [CMake](https://cmake.org/)
  * 3.0 or higher
  * If you do not want to add CMake path to environment variable, you must type fullpath of CMake when build library.
* Visual Studio
  * Recommended 2017
* [.NET Core 2.0](https://www.microsoft.com/net/core)

# How to build dlib
DlibDotNet.Native requires dlib.lib. You can refer [official page](http://dlib.net/compile.html)

# How to build DlibDotNet.Native
## Preparations
1. Clone Dlib.Net repository to any directory
1. Download dlib package from [officail site](http://dlib.net/)
1. Download giflib package from [dowload page](https://sourceforge.net/projects/giflib/)
1. Extract dlib and giflib files to any directory
1. Modify giflib files
   * Replace **#include <unistd.h>** to **#include <io.h>** in all files
1. Add the following environment variable to system
   * DLIB_PATH
     * Ex. D:/Works/Lib/DLib/19.7
     * You must NOT include dlib directory. You should use **D:/Works/Lib/DLib/19.7**  rather than **D:/Works/Lib/DLib/19.7/dlib**
   * GIFLIB_PATH
     * Ex. D:/Works/Lib/giflib/5.1.4
## Build
1. Open **DlibDotNet\src\DlibDotNet.Native** in command prompt
1. Type the following code in a console:
```
mkdir build
cd build
cmake -G "Visual Studio 15 2017 Win64" ..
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
1. Open **DlibDotNet\src\DlibDotNet.Native** in console
1. Type the following code in a console:
```
dotnet build -c Release
```
Or
```
dotnet build -c Debug
```