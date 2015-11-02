Welcome to the EveryTrace wiki!

# Introduction

## Ways a program exits

1. Comes to end of main program.
1. Segfault
1. Exit handler called in a library
1. Call to exit()
1. Uncaught C++ exception

## Problems to overcome

1. Libraries that set an exception handler themselves.
2. Getting base references for all libraries.
   http://stackoverflow.com/questions/1681060/library-path-when-dynamically-loaded

# Prerequisites

1. GNU Compilers.  Fortran (optional)
1. OpenMPI (optional)
1. Python 2.7 or 3

# Installation

Configure and build with CMake.  For example:

    mkdir build; cd build
    cmake \
        -DCMAKE_CXX_COMPILER=g++ \
        -DCMAKE_C_COMPILER=gcc \
        -DCMAKE_Fortran_COMPILER=gfortran \
        -DCMAKE_INSTALL_PREFIX:PATH=$MACPORTS/opt/everytrace \
        -DUSE_FORTRAN=YES \
        -DUSE_MPI=YES \
	..
    make install

# Instrumenting Your Libraries

Link 