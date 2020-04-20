# Packages

You can install the following nuget packages.

* **DlibDotNet**
  * For only CPU.
* **DlibDotNet.CUDA92**
  * For computer installed CUDA 9.2.
* **DlibDotNet.CUDA100**
  * For computer installed CUDA 10.0.
* **DlibDotNet.MKL**
  * For intel CPU and use Intel Math Kernel Library
* **DlibDotNet-ARM**
  * For only ARM CPU. It is alpha release and experimental.

# Requirements

### Windows

* Visual C++ 2017 Redistributable Package
* (Optional for CUDA package) [NVIDIA Driver](https://www.nvidia.co.jp/Download/index.aspx?lang=en)
  * We recommend to install latest driver suitable your graphic card and check whether availability CUDA.
* (Optional for CUDA package) [CUDA](https://developer.nvidia.com/cuda-downloads)
* (Optional for CUDA package) [cuDNN](https://developer.nvidia.com/rdp/cudnn-download)
  * Install it to CUDA_HOME directory
* (Optional for MKL pacakge) [Intel Math Kernel Library](https://software.intel.com/en-us/mkl/choose-download)
  * Deploy the following libraries to application directory from Intel MKL 2019 Initial Release
    * libiomp5md.dll
    * mkl_core.dll
    * mkl_def.dll
    * mkl_intel_thread.dll

### Linux

* X11
  * Ubuntu: `sudo apt-get install libx11-6`
* OpenBLAS
  * Ubuntu: `sudo apt-get install libopenblas-dev`
* (Optional for CUDA package) [CUDA](https://developer.nvidia.com/cuda-downloads)
  * We recommend to install latest driver suitable your graphic card and check whether availability CUDA.
* (Optional for CUDA package) [cuDNN](https://developer.nvidia.com/rdp/cudnn-download)
* (Optional for MKL pacakge) [Intel Math Kernel Library](https://software.intel.com/en-us/mkl/choose-download)

### OSX

* X11
  * Install from [here](https://support.apple.com/en-us/HT201341)
  * `brew cask install xquartz`
* (Optional for MKL pacakge) [Intel Math Kernel Library](https://software.intel.com/en-us/mkl/choose-download)

# Install

### Visual Studio

````
PM> Install-Package DlibDotNet
````

### .NET CLI

````
> dotnet add package DlibDotNet
````