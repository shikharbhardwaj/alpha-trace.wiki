Welcome to the alpha-trace wiki!

This project aims to create a minimal raytracer written in C++

The idea and implementation of this project would not have been possible without [Scratchapixel](http://www.scratchapixel.com/index.php). It is an excellent resource for those looking to get started with the basics of computer graphics.

## Overview

The project is written in C++ and the source is organised into sub directories of the project root, according to their usage.

### Directory structure

 - *build*: This folder contains all build files, and is removed on a clean. See
   **building** section for build instructions.
 - *doc*: Any notes and docs are here.
 - *src*: This includes all the source files which belong to the project
 - *include*: Any headers included within the project
 - *spike*: Any small testcases, ideas or implementations live here
 - *thirdparty*: All third party headers, libs etc live here.
 - *cfg*: Custom config for the project.
 - *test*: All test code files.

### Build instructions

As the project is under active development, the builds may fail. 

To build the project, make sure the following dependencies are met 

 * CMake (version 2.6 or greater)
 * `make`
 * `C++11` compliant compiler set up with appropriate standard headers and libraries(tested with `g++-4.8` & `clang++-3.6`)
 * `google-benchmark` for compiling benchmarks


 1. Clone the project and navigate to the `build` directory.
 2. `cmake ..`
 3. `make all`

Hopefully makes all targets.

