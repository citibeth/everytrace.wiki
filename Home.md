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

# Building with Everytrace

1. Compile everything with ``-g`` flag.
1. Set up your program and libraries to call ``everytrace_exit(int retcode)`` when an error has occurred and the program must exit:
    #include <everytrace.h>
    if (theres_a_problem) {
        fprintf(stderr, "There is a problem!\n");
        everytrace_exit(17);
    }
or in Fortran:
    use iso_fortran_env, only : error_unit
    if (theres_a_problem) then
        write(error_unit,*) 'There is a problem'
        call everytrace_exit(17)
    end if

1. Link ``lib/everytrace_refaddr_gcc.o`` into every shared library you create.
1. Call ``everytrace_init()`` at the beginning of your program:
    #include <everytrace.h>
    int main(int argc, char **argv) {
        everytrace_init()
        ...
    }
or alternatively in Fortran:
    program myprogram
    use everytrace
    call everytrace_init
    ...
    end program
1. Link to the appropriate Everytrace library, depending on your program:
 * **No Fortran (C/C++ only)**: ``libeverytrace_c.so``
 * **No Fortran (C/C++ only) + MPI**: ``libverytrace_c_mpi.so``
 * **Has Fortran**: ``libeverytrace_cf.so``
 * **Has Fortran + MPI** ``libeverytrace_cf_mpi.so``

Note that if your program is mixed C/C++ and Fortran, then you should use the appropriate Fortran version of the library.

# Running with Everytrace

1. Set the ``EVERYTRACE`` environment variable:
    export EVERYTRACE=1

2. Run with ``mpilabel``, for example:
    nice mpirun -np 6 mpilabel <my-mpi-program> [my-args] >log 2>&1 &
    tail -f log

3. When it crashes, analyze the log file:
    everytrace log
