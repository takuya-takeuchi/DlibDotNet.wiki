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

### Linux

* X11
  * Ubuntu: `sudo apt-get install libx11-6`
* OpenBLAS
  * Ubuntu: `sudo apt-get install libopenblas-dev`

### OSX

* X11
  * Install from [here](https://support.apple.com/en-us/HT201341)
  * `brew cask install xquartz`

# Install

### Visual Studio

````
PM> Install-Package DlibDotNet
````

### .NET CLI

````
> dotnet add package DlibDotNet
````