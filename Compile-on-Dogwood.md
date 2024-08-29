This is how to compile qball on Dogwood. It is fairly simple as all the libraries needed are already installed in the machine.

First download Qball for github:

```
git clone https://github.com/chrsshpr/QBACH
```

Enter the new directory:

```
cd QBACH
```

and create the configuration files (this is part of the autotools framework that Qball uses to configure and compile the program)

```
autoreconf -i
```

Load the following modules needed for compiling 

```
module load mvapich2_2.3a/intel_17.2
module load intel/19.4
```

Save the following into ``` file_name.sh ``` (this is the configure script specifying all the necessary libraries) and then run the script by typing ```sh file_name.sh```

```
#LIBHOME=/nas/longleaf/apps/intel/17.2/intel/compilers_and_libraries_2017.2.174/linux/mkl/lib/intel64
LIBHOME=/nas/longleaf/apps/intel/19.4/intel/compilers_and_libraries_2019.4.227/linux/mkl/lib/intel64
#MKLDIR=/nas/longleaf/apps/intel/17.2/intel/compilers_and_libraries_2017.2.174/linux/mkl
MKLDIR=/nas/longleaf/apps/intel/19.4/intel/compilers_and_libraries_2019.4.227/linux/mkl
MPIDIR=/usr/mpi/intel/mvapich2-2.3a/
BLASDIR=$LIBHOME
LAPACKDIR=$LIBHOME
SCALAPACK_DIR=$LIBHOME
SCALAPACKLIB=$SCALAPACK_DIR/libmkl_scalapack_lp64.a
LAPACKLIB=$LAPACKDIR/libmkl_lapack95_lp64.a

export CXX=mpicc
export CC=mpicxx
export LIBS_BLAS="-L$LIBHOME/libmkl_blas95_lp64.a "
export MKLROOT="/21dayscratch/scr/c/h/chrsshpr/Intel/intel/mkl"

DFLAGS="-DUSE_MPI -DPRINTALL -DUSE_CSTDIO_LFS -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64"

INCLUDE=" -I$MKLDIR/include -I$MPIDIR/include"

LIBPATH=" -L$LAPACKDIR -L$BLASDIR -L$MKLDIR/lib/intel64 -L$MPIDIR/lib64 "

export PLIBS=" -lmkl_scalapack_lp64 -lmkl_blacs_intelmpi_lp64"
export LIBS="-lmkl_intel_lp64 -lmkl_sequential -lmkl_core -lirc -lsvml -lpthread $PLIBS $LAPACKLIB" #-lxlf90_r -lxlfmath -lxlsmp"
export LDFLAGS="$LIBPATH $LIBS -lc -lnss_files -lnss_dns -lresolv" #-qstaticlink -qarch=qp

export CFLAGS=" -g -O3 -DUSE_MPI -DSCALAPACK $INCLUDE $DFLAGS"
export CXXFLAGS=" -g -O3 -DUSE_MPI -DSCALAPACK $INCLUDE $DFLAGS"

# don't need xerces with QBACH

./configure --with-lapack=/21dayscratch/scr/c/h/chrsshpr/Intel/intel/mkl/2024.1/lib/intel64/libmkl_lapack95_lp64.a --prefix=/path/to/code
```

Finally build the code 
```
make -j 10
make install
```