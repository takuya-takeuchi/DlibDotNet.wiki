# Requirements
* [dlib](http://dlib.net/)
  * You need not to download dlib
  * dlib includes [libjpeg](http://www.ijg.org/), [libpng](http://libpng.org/pub/png/libpng.html) and [zlib](https://zlib.net/)
* [CMake](https://cmake.org/)
  * 3.0 or higher
  * If you do not want to add CMake path to environment variable, you must type fullpath of CMake when build library.
* [PowerShell Core](https://github.com/PowerShell/PowerShell)
  * 6.2 or higher
* [.NET Core 2.0](https://www.microsoft.com/net/core)
* (Optional for using MKL) [Intel Math Kernel Library](https://software.intel.com/en-us/mkl/choose-download)

# Preparations

````
git clone https://github.com/takuya-takeuchi/DlibDotNet
cd DlibDotNet
./Initialize.sh
````
## Install X11
* Please refer [About X11 for Mac](https://support.apple.com/en-us/HT201341)

#### :bulb: NOTE

You need to launch XQuarts when use GUI functions of DlibDotNet

# How to build DlibDotNet.Native

## Build
1. Open **DlibDotNet/src/DlibDotNet.Native** in console
1. Type the following code in a console:
```
$ pwsh Build.ps1 <Release/Debug> <cpu/mkl> <32/64> <desktop>
```

* Install [Intel Math Kernel Library](https://software.intel.com/en-us/mkl/choose-download) if you want to use Intel MKL

3. libDlibDotNetNative.dylib will be in **build_*\Release** or **build_*\Debug**

# How to build DlibDotNet.Native.Dnn

## Build
1. Open **DlibDotNet/src/DlibDotNet.Native.Dnn** in console
1. Type the following code in a console:
```
$ pwsh Build.ps1 <Release/Debug> <cpu/mkl> <32/64> <desktop>
```

* Install [Intel Math Kernel Library](https://software.intel.com/en-us/mkl/choose-download) if you want to use Intel MKL

3. libDlibDotNetNativeDnn.dylib will be in **build_*\Release** or **build_*\Debug**

# How to build DlibDotNet
## Preparations
1. Install .NET Core 2.0 by following the [official page](https://www.microsoft.com/net/core)
## Build
1. Open **DlibDotNet/src/DlibDotNet** in console
1. Type the following code in a console:
```
dotnet build -c <Release/Debug>
```