# Building Instructions

## Linux
Tested on a mint Ubuntu 16.04, desktop version.

### Prerequisites:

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

### Prerequisites:

* Tools
    * install Homebrew package manager: `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`. More info of what [Homebrew](https://brew.sh/) is.
    * install git and cmake using Hombebrew : `brew install git cmake`  

* OpenCL
    * Open CL is already installed on macOS. 
    * add C++ bindings (v1.2) [more details here](https://rageandqq.github.io/blog/2018/03/09/opencl-mac-cpp.html)

* Boost
    * install boost using Homebrew: `brew install git boost`

# Tutorials

* clone repository `git clone https://github.com/gcielniak/OpenCL-Tutorials.git`
* change the branch to multi_os `git checkout multi_os`
* build: `mkdir build & cd build`, `cmake ..`, `make` 

Each tutorial has a separate directory with executables, kernels and other files.
