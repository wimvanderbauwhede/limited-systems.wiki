# Installing OpenCL on the Raspberry Pi 3

There is no official OpenCL implementation for Arm CPUs, but fortunately there is [pocl](http://portablecl.org/) (Portable Computing Language), a portable open source implementation of the OpenCL standard (1.2 with some 2.0 features supported). This tutorial explains how to build _pocl_ on the Raspberry Pi 3 B+ running Raspbian Stretch. This OpenCL implementation only supports the CPU on the Raspberry Pi 3, the GPU is not supported.

## Prerequisites

### Prepare the system
First update and upgrade your system packages using following commands. This takes quite long.

    sudo apt update  
    sudo apt upgrade  
    sudo apt-get autoremove  

Then add the Debian Stretch repository to the package repository list. Create a file `debian-stretch.list` in the folder `/etc/apt/sources.list.d/` with the following content:

    deb [trusted=yes] http://ftp.de.debian.org/debian stretch main

Run `sudo apt update` again. You can ignore the the warning about missing public keys.

### Install some dependencies

    sudo apt install libhwloc-dev ocl-icd-opencl-dev libglew-dev libedit-dev zlib1g-dev

The first two of these, `hwloc` and `ocl-icd`, are OpenCL specific:

#### Portable Hardware Locality (hwloc)

The [hwloc](https://www.open-mpi.org/projects/hwloc/) (Portable Hardware Locality) software package provides a portable abstraction (across OS, versions, architectures, ...) of the hierarchical topology of modern architectures, including NUMA memory nodes, sockets, shared caches, cores and simultaneous multithreading. It also gathers various system attributes such as cache and memory information as well as the locality of I/O devices such as network interfaces, InfiniBand HCAs or GPUs.

_hwloc_ primarily aims at helping applications with gathering information about increasingly complex parallel computing platforms so as to exploit them accordingly and efficiently. 

_hwloc_ may also help many applications just by providing a portable CPU and memory binding API and a reliable way to find out how many cores and/or hardware threads are available.

#### OpenCL ICD loader

ICD stands for Installable Client Driver. The OpenCL ICD extension (cl_khr_icd) allows multiple implementations of OpenCL to co-exist on the same system. The [OpenCL ICD Loader](https://www.khronos.org/news/permalink/opencl-installable-client-driver-icd-loader) library allows applications to choose a platform from the list of installed platforms and dispatches OpenCL API calls to the underlying implementation. The Open Source implementation used by _pocl_ is [ocl-id](https://github.com/OCL-dev/ocl-icd). There is also an implementation provided by the [Khronos Group](https://github.com/KhronosGroup/OpenCL-ICD-Loader).

### Install LLVM and CLang

The [LLVM project](https://llvm.org/) is a collection of modular and reusable compiler and toolchain technologies. Despite its name, LLVM has little to do with traditional virtual machines. The name "LLVM" itself is not an acronym; it is the full name of the project.

The [Clang project](https://clang.llvm.org/) provides a language front-end and tooling infrastructure for languages in the C language family (C, C++, Objective C/C++, OpenCL, CUDA, and RenderScript) for the LLVM project.

    sudo apt install clang-3.8 libclang-3.8-dev

### Install CMake ans SCons

[CMake](https://cmake.org/) is an open-source, cross-platform family of tools designed to build, test and package software. CMake is used to control the software compilation process using simple platform and compiler independent configuration files, and generate native makefiles and workspaces that can be used in the compiler environment of your choice.

    sudo apt install cmake

[SCons](https://scons.org/) is an Open Source software construction tool—that is, a next-generation build tool. Think of SCons as an improved, cross-platform substitute for the classic Make utility with integrated functionality similar to autoconf/automake and compiler caches such as ccache. In short, SCons is an easier, more reliable and faster way to build software.

    sudo apt install scons

<!--
# LLVM 3.7 + CLang => Version 1.2: Supports LLVM 6.0 and 7.0. pocl-1.2.tar.gz
sudo apt install clang-3.7 libclang-3.7-dev  


# CMake 3.5.2 => cmake-3.13.1.tar.gz
wget https://cmake.org/files/v3.5/cmake-3.5.2.tar.gz  
tar xvf https://cmake.org/files/v3.5/cmake-3.5.2.tar.gz  
cd cmake-3.5.2  
./bootstrap  
make  
sudo make install  

*** WV: I installed the cmake from apt
-->
<!--
# Experimental OpenGL ES Hardware renderer

Must be ran via a `sudo raspi-config`. The setting to enable the experimental hardware rasterizer is found in the `Advanced Options->GL Driver` section. After changing this the RPI3 **MUST** be rebooted!

*** WV: I ignored this
-->
## Build `pocl` from source

### Get and unpack the archive

We use pocl version 0.13 as that is the one supporting the LLVM version from the Raspbian repository (3.8). If you want a more recent version you would have to [build LLVM and Clang from source](https://solarianprogrammer.com/2018/04/22/raspberry-pi-raspbian-install-clang-compile-cpp-17-programs/) and [get the pocl sources from GitHub](https://github.com/pocl/pocl). 

    wget http://portablecl.org/downloads/pocl-0.13.tar.gz
    tar -zxvf pocl-0.13.tar.gz
    cd pocl-0.13


<!--    
Use git clone rather than a release archive.

    git clone https://github.com/ogmacorp/pocl.git  

The commit at the time of writing was `94fba9f510e678cd7f8fc988c01618e1ae93dfdf` so if the build would fail, checkout this commit and build again:

    git checkout 94fba9f510e678cd7f8fc988c01618e1ae93dfdf


cd pocl  
git checkout release_0_13-updates  => *** WV: I forgot this!
-->
### Patch the `cmake` configuration

You can download the [modified CMakeLists.txt](https://github.com/wimvanderbauwhede/limited-systems/blob/master/OpenCL/CMakeLists.txt) file or change your local file:

On line 335 of `CMakeLists.txt`, add `-std=gnu++11` as follows:

    set(DEFAULT_KERNEL_CLANGXX_FLAGS "-std=gnu++11 -DVML_NO_IOSTREAM ${CLANGXX_STDLIB}")



### Build `pocl` 

    mkdir build
    cd build  
    cmake -DLLC_HOST_CPU=cortex-a53 -DWITH_LLVM_CONFIG=/usr/bin/llvm-config-3.8 -DSTATIC_LLVM=1 -DENABLE_ICD=1 ..  
    make  
    sudo make install  

If you have a lot of time you can run the full test suite by running `make check`. For a quick test if everything works, build and run the [trivial_opencl_program.c](https://raw.githubusercontent.com/wimvanderbauwhede/limited-systems/master/OpenCL/trivial_opencl_program.c):

    pi@raspberrypi:~ $ gcc -Wno-deprecated-declarations -o trivial_opencl_program trivial_opencl_program.c -lOpenCL
    pi@raspberrypi:~ $ ./trivial_opencl_program
    Success

<!--
*** WV: I used the archive instead to make sure it matches clang 3.8
*** WV: That failed, then I tried the git repo, we get past the " is not a macro" error.
*** WV: This takes again very long but at 12:00 the build is at 71% there are warnings, and a bit later it fails entirely.

So I  did

git checkout release_0_13-updates

cmake -DLLC_HOST_CPU=cortex-a53 -DWITH_LLVM_CONFIG=/usr/bin/llvm-config-3.8 -DSTATIC_LLVM=1 -DENABLE_ICD=1 ..  

12:22 this fails with the old  error: "isfinite is not a macro"

But I worked out where to change it in :

On line 335 of `CMakeLists.txt`, add `-std=gnu++11` as follows:

    set(DEFAULT_KERNEL_CLANGXX_FLAGS "-std=gnu++11 -DVML_NO_IOSTREAM ${CLANGXX_STDLIB}")

So I reverted to the archive and the original cmake command line.
So far, we got to 50% again ...
Around 80% , lots of warnings ...
-->

## Some useful tools

These tools are not essential but building them is very easy and quick.

First, create a directory `bin` in your `$HOME` directory. The default `.profile` will add this automatically to your `$PATH`.

    cd ~
    mkdir bin
    . .profile

### Oblomov's `clinfo`

`clinfo` is a simple command-line application that enumerates all possible (known) properties of the OpenCL platform and devices available on the system.

    pi@raspberrypi:~ $ git clone https://github.com/Oblomov/clinfo.git  
    pi@raspberrypi:~ $ cd clinfo  
    pi@raspberrypi:~ $ make  

    pi@raspberrypi:~ $ ./clinfo  

<!--
# WIP Pocl Neon support
cmake -DLLC_HOST_CPU=cortex-a53 -DWITH_LLVM_CONFIG=/usr/bin/llvm-config-3.8 -DSTATIC_LLVM=1 -DENABLE_ICD=1 -DEXTRA_KERNEL_CL_FLAGS=-mfpu=neon -DEXTRA_KERNEL_CXX_FLAGS=-mfpu=neon ..  

*** WV: I will try this later
-->

### Krishnaraj Bhat's `clpeak`

`clpeak` is a synthetic benchmarking tool to measure peak capabilities of opencl devices. It only measures the peak metrics that can be achieved using vector operations and does not represent a real-world use case.

    git clone https://github.com/krrishnarraj/clpeak.git  
    cd clpeak  
    mkdir build; cd build  
    cmake ..  
    make  
    sudo cp clpeak  ~/bin

## Raspbian Jessie on Raspberry Pi 3 B+ system information


### Linux kernel version

    pi@raspberrypi:~ $ uname -a
    Linux raspberrypi 4.14.79-v7+ #1159 SMP Sun Nov 4 17:50:20 GMT 2018 armv7l GNU/Linux

### C++ compiler version

    pi@raspberrypi:~ $ g++ --version
    g++ (Raspbian 6.3.0-18+rpi1+deb9u1) 6.3.0 20170516

### Linker version

    pi@raspberrypi:~ $ ldd --version
    ldd (Debian GLIBC 2.24-11+deb9u3) 2.24
