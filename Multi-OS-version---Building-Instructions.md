# Tutorials

To build the tutorials you will first need to setup your environment - see instructions below for your OS. In addition to your compiler, you will need: git, cmake, opencl and boost.

When the environment is ready, follow these instructions:
* clone repository `git clone https://github.com/gcielniak/OpenCL-Tutorials.git`
* change the branch to multi_os `git checkout multi_os`
* build: `mkdir build & cd build`, `cmake ..`, `make` 

Each tutorial has a separate directory with executables, kernels and other files.

# Environment Setup

## Windows

Tested on Windows 10.

* Tools
    * You will need to download and install [Visual Studio](https://visualstudio.microsoft.com/), [Git](https://git-scm.com/downloads) and [CMake](https://cmake.org/download/).
  
* OpenCL
    * [Intel SDK for OpenCL Applications](https://software.intel.com/en-us/intel-opencl). You will need to register to be able to download the file.

* Boost 
    * download the latest [Windows binaries](https://sourceforge.net/projects/boost/files/boost-binaries/) and install to the default directory (e.g. `C:\local`). You will need to choose the right version for your VS: e.g. `boost_1_69_0-msvc-14.1-64.exe` for VS2017.
    * add environmental variables so that CMake can locate your Boost installation: `setx BOOST_INCLUDEDIR C:\local\boost_1_69_0` and `setx BOOST_LIBRARYDIR C:\local\boost_1_69_0\lib64-msvc-14.1`. This will need to be modified if you use a different version of Boost or VS.

## Linux
Tested on a mint Ubuntu 16.04, desktop version.

* Tools
   * git, cmake : `sudo apt-get install git cmake`  

* OpenCL
   * install development files: `sudo apt-get install ocl-icd-opencl-dev`
   * add C++ bindings (v1.2): `sudo wget https://www.khronos.org/registry/OpenCL/api/2.1/cl.hpp -O /usr/include/CL/cl.hpp`

* Boost
   * install development files: `sudo apt-get install libboost-all-dev`
   * upgrade to the newest version containing the Compute library (has to be >= 1.61)
       * download sources: `wget -O boost_1_69_0.tar.gz https://dl.bintray.com/boostorg/release/1.69.0/source/boost_1_69_0.tar.gz`
       * unpack `tar xzvf boost_1_69_0.tar.gz`
       * build `cd boost_1_69_0`, `./bootstrap.sh --prefix=/usr/` and `./b2`. You can use `./b2 -j number_of_cores` for faster compilation.
       * and install `sudo ./b2 install`

## macOS
Tested on OS X El Captain.

* Tools
    * install Homebrew package manager: `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`. More info on what [Homebrew](https://brew.sh/) is.
    * install git and cmake using Hombebrew : `brew install git cmake`  

* OpenCL
    * Open CL is already installed on macOS. 
    * add C++ bindings (v1.2) [more details here](https://rageandqq.github.io/blog/2018/03/09/opencl-mac-cpp.html)

* Boost
    * install boost using Homebrew: `brew install boost`

