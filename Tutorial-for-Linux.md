# Requirements
* [dlib](http://dlib.net/)
  * You need not to download dlib
  * dlib includes [libjpeg](http://www.ijg.org/), [libpng](http://libpng.org/pub/png/libpng.html) and [zlib](https://zlib.net/)
* [CMake](https://cmake.org/)
  * 3.0 or higher
  * If you do not want to add CMake path to environment variable, you must type fullpath of CMake when build library.
* [.NET Core 2.0](https://www.microsoft.com/net/core)
* [PowerShell Core](https://github.com/PowerShell/PowerShell)
  * 6.2 or higher
* [.NET Core 2.0](https://www.microsoft.com/net/core)
* (Optional for using CUDA) [CUDA](https://developer.nvidia.com/cuda-downloads)
* (Optional for using CUDA) [cuDNN](https://developer.nvidia.com/rdp/cudnn-download)
* (Optional for using MKL) [Intel Math Kernel Library](https://software.intel.com/en-us/mkl/choose-download)

# How to build dlib
DlibDotNet.Native requires libdlib.a. You can refer [official page](http://dlib.net/compile.html)

# Preparations

````
git clone https://github.com/takuya-takeuchi/DlibDotNet
cd DlibDotNet
./Initialize.sh
````

## RHEL/Fedora/CentOS 7
```
$ sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
$ sudo rpm -Uvh https://packages.microsoft.com/config/centos/7/packages-microsoft-prod.rpm
$ sudo yum update
$ sudo yum groupinstall 'Development tools'
$ sudo yum install -y dotnet-sdk-2.1 openblas-devel powershell cmake3
$ sudo ln -s /usr/bin/cmake3 /usr/bin/cmake
$ sudo yum install https://github.com/PowerShell/PowerShell/releases/download/v7.2.2/powershell-lts-7.2.2-1.rh.x86_64.rpm
```
## Ubuntu/debian
```
sudo apt-get install libx11-dev libopenblas-dev
```

# How to build DlibDotNet.Native

## Build

1. Open **DlibDotNet/src/DlibDotNet.Native** in console
1. Type the following code in a console:
```
$ pwsh Build.ps1 <Release/Debug> <cpu/cuda> <32/64> <desktop/uwp> <optional: cuda version [92/100/101]
```

* Install [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads) and [cuDNN](https://developer.nvidia.com/rdp/cudnn-download) if you want to use CUDA
* Install [Intel Math Kernel Library](https://software.intel.com/en-us/mkl/choose-download) if you want to use Intel MKL
  * Use apt-get to install Intel Math Kernel Library
````
$ apt-get update
$ apt install -y wget apt-transport-https
$ wget https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS-2019.PUB
$ apt-key add GPG-PUB-KEY-INTEL-SW-PRODUCTS-2019.PUB
$ sh -c 'echo deb https://apt.repos.intel.com/mkl all main > /etc/apt/sources.list.d/intel-mkl.list'
$ apt-get update
$ apt-get install -y intel-mkl-64bit-2019.0-045
````

3. libDlibDotNetNative.so will be in **build_*\Release** or **build_*\Debug**

# How to build DlibDotNet.Native.Dnn

## Build

1. Open **DlibDotNet/src/DlibDotNet.Native.Dnn** in console
1. Type the following code in a console:
```
$ pwsh Build.ps1 <Release/Debug> <cpu/cuda/mkl> <32/64> <desktop/uwp> <optional: cuda version [92/100/101]
```

* Install [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads) and [cuDNN](https://developer.nvidia.com/rdp/cudnn-download) if you want to use CUDA
* Install [Intel Math Kernel Library](https://software.intel.com/en-us/mkl/choose-download) if you want to use Intel MKL
  * Use apt-get to install Intel Math Kernel Library
````
$ apt-get update
$ apt install -y wget apt-transport-https
$ wget https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS-2019.PUB
$ apt-key add GPG-PUB-KEY-INTEL-SW-PRODUCTS-2019.PUB
$ sh -c 'echo deb https://apt.repos.intel.com/mkl all main > /etc/apt/sources.list.d/intel-mkl.list'
$ apt-get update
$ apt-get install -y intel-mkl-64bit-2019.0-045
````

3. libDlibDotNetNativeDnn.so will be in **build_*\Release** or **build_*\Debug**

# How to build DlibDotNet
## Preparations
1. Install .NET Core 2.0 by following the [official page](https://www.microsoft.com/net/core)
## Build
1. Open **DlibDotNet/src/DlibDotNet** in console
1. Type the following code in a console:

1. Open **DlibDotNet\src\DlibDotNet** in console
1. Type the following code in a console:
```
dotnet build -c <Release/Debug>
```