# How to use CUDA
## Preparations
1. Clone Dlib.Net repository to any directory
1. Download dlib package from [officail site](http://dlib.net/)
1. Extract dlib file to any directory

## Build for Windows
1. Open **DlibDotNet\src\DlibDotNet.Native** or **DlibDotNet\src\DlibDotNet.Native.Dnn** in command prompt
1. Type the following code in a console:
```
mkdir build
cd build
cmake -G "Visual Studio 15 2017 Win64" -T host=x64 ^
      -D DLIB_PATH=D:/Works/Lib/DLib/19.8 ^
      -D DLIB_USE_CUDA=ON ^
      -D CMAKE_PREFIX_PATH=D:/Works/Lib/NVIDIA/cuDNN/9.1/7.0/Win10 ^
      ..
cmake --build . --config Release
```

## Build for Linux
1. Open **DlibDotNet/src/DlibDotNet.Native** or **DlibDotNet/src/DlibDotNet.Native.Dnn** in command prompt
1. Type the following code in a console:
```
mkdir build
cd build
export CUDA_PATH=/usr/local/cuda-10.0
export PATH=$CUDA_PATH/bin:$PATH
export LD_LIBRARY_PATH=$CUDA_PATH/lib64:$LD_LIBRARY_PATH
cmake -D DLIB_PATH=/media/hdd/work/Lib/DLib/19.15 \
      -D DLIB_USE_CUDA=ON \
      -D CUDA_cublas_device_LIBRARY=/usr/local/cuda-10.0/lib64/libcublas_static.a
      ..
cmake --build . --config Release
```

## Build for MacOS
1. Open **DlibDotNet/src/DlibDotNet.Native** or **DlibDotNet/src/DlibDotNet.Native.Dnn** in command prompt
1. Type the following code in a console:
```
mkdir build
cd build
export CUDA_PATH=/usr/local/cuda
export PATH=$CUDA_PATH/bin:$PATH
export LD_LIBRARY_PATH=$CUDA_PATH/lib64:$LD_LIBRARY_PATH
cmake -D DLIB_PATH=/media/hdd/work/Lib/DLib/19.15 \
      -D DLIB_USE_CUDA=ON \
      ..
cmake --build . --config Release
```

## How to use
Built library requires CUDA libraries. Therefore, you should copy them to directory which are deployed ***DLibDotNet.dll***.
You can use [Dependency Walker](http://www.dependencywalker.com/) to check libraries that ***DLibDotNet.Natieve.dll*** and ***DLibDotNet.Natieve.Dnn.dll*** require.