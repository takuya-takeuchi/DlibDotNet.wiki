# How to use CUDA
## Preparations
1. Clone Dlib.Net repository to any directory
1. Download dlib package from [officail site](http://dlib.net/)
1. Extract dlib file to any directory

## Build
1. Open **DlibDotNet\src\DlibDotNet.Native** or **DlibDotNet\src\DlibDotNet.Native.Dnn** in command prompt
1. Type the following code in a console:
```
mkdir build
cd build
cmake -G "Visual Studio 15 2017 Win64" -T host=x64 ^
      -D DLIB_PATH=D:/Works/Lib/DLib/19.8 ^
      -D CMAKE_PREFIX_PATH=D:/Works/Lib/NVIDIA/cuDNN/9.1/7.0/Win10 ^
      ..
```

## How to use
Built library requires CUDA libraries. Therefore, you should copy them to directory which are deployed ***DLibDotNet.dll***.
You can use [Dependency Walker](http://www.dependencywalker.com/) to check libraries that ***DLibDotNet.Natieve.dll*** and ***DLibDotNet.Natieve.Dnn.dll*** require.