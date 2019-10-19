# Requirements
* [dlib](http://dlib.net/)
  * You need not to download dlib
  * dlib includes [libjpeg](http://www.ijg.org/), [libpng](http://libpng.org/pub/png/libpng.html) and [zlib](https://zlib.net/)
* [CMake](https://cmake.org/)
  * 3.0 or higher
  * If you do not want to add CMake path to environment variable, you must type fullpath of CMake when build library.
* [.NET Core 2.0](https://www.microsoft.com/net/core)
# How to build dlib
DlibDotNet.Native requires libdlib.a. You can refer [official page](http://dlib.net/compile.html)

# Preparations

````
git clone https://github.com/takuya-takeuchi/DlibDotNet
cd DlibDotNet
./Initialize.sh
````

## RHEL and Fedora
```
sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
sudo yum install libX11-devel openblas-devel
```
## Ubuntu and debian
```
sudo apt-get install libx11-dev libopenblas-dev
```

# How to build DlibDotNet.Native

## Build

1. Open **DlibDotNet/src/DlibDotNet.Native** in console
1. Type the following code in a console:
```
mkdir build
cd build
cmake ..
```
3. Type the following code in a console:
```
cmake --build . --config Release
```
Or
```
cmake --build . --config Debug
```
4. libDlibDotNetNative.so will be in **build**

# How to build DlibDotNet.Native.Dnn

## Build

1. Open **DlibDotNet/src/DlibDotNet.Native.Dnn** in console
1. Type the following code in a console:
```
mkdir build
cd build
cmake ..
```
3. Type the following code in a console:
```
cmake --build . --config Release
```
Or
```
cmake --build . --config Debug
```
4. libDlibDotNetNativeDnn.so will be in **build**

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
dotnet msbuild /p:Configuration=Release
mkdir -p bin/Release/netcoreapp2.0
mv bin/ReleaseLinux/netcoreapp2.0/* bin/Release/netcoreapp2.0
cp ../../src/DlibDotNet.Native/build/libDlibDotNet.Native.so bin/Release/netcoreapp2.0/
dotnet run --configuration Release --no-build
```
