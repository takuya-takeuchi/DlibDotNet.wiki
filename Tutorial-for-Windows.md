# Requirements
* [dlib](http://dlib.net/)
  * dlib includes [libjpeg](http://www.ijg.org/), [libpng](http://libpng.org/pub/png/libpng.html) and [zlib](https://zlib.net/)
* [giflib](http://giflib.sourceforge.net/)
* [CMake](https://cmake.org/)
  * 3.0 or higher
  * If you do not want to add CMake path to environment variable, you must type fullpath of CMake when build library.
* Visual Studio
  * Recommended 2017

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
cmake -G "Visual Studio 15 2017 Win64" -DDLIB_JPEG_SUPPORT=ON -DDLIB_PNG_SUPPORT=ON -DDLIB_GIF_SUPPORT=ON ..
```
3. Open **build\DlibDotNet.Native.vcxproj** by text editor
3. Replace **_WINDOWS** to **_WINDOWS;DLIB_JPEG_SUPPORT;DLIB_PNG_SUPPORT;DLIB_GIF_SUPPORT**
   * It it NOT necessary if you need to manipulate jpeg, png and gif images.
3. Type the following code in a console:
```
cmake --build . --config Release
```
Or
```
cmake --build . --config Debug
```
6. Binary files will be in **build\Release** or **build\Debug**