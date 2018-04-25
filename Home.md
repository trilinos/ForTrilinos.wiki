Welcome to the ForTrilinos wiki!

## Build on Titan
Per @mattbement instructions:

First, swap modules:
```shell
$ module swap PrgEnv-pgi PrgEnv-gnu
$ module load cmake3/3.9.0 acml
```
Then, configure using the following script
```bash
#!/usr/bin/env bash

EXTRA_ARGS=$@

rm -f CMakeCache.txt
rm -rf CMakeFiles/

ARGS=(
    -D CMAKE_BUILD_TYPE=Debug

    -D BUILD_SHARED_LIBS=ON
    -D MPI_EXEC="/sw/xk6/xalt/0.7.5/bin/aprun"
    -D MPI_EXEC_NUMPROCS_FLAG="-n"

    ### COMPILERS AND FLAGS ###
    -D Trilinos_ENABLE_Fortran=ON
    -D CMAKE_CXX_FLAGS="-Wall -Wpedantic"

    ### TPLs ###
    -D TPL_ENABLE_MPI=ON
    -D TPL_ENABLE_BLAS=ON
      -D BLAS_LIBRARY_NAMES=acml
      -D BLAS_LIBRARY_DIRS=/opt/acml/5.3.1/gfortran64/lib
    -D TPL_ENABLE_LAPACK=ON
      -D LAPACK_LIBRARY_NAMES=acml
      -D LAPACK_LIBRARY_DIRS=/opt/acml/5.3.1/gfortran64/lib

    ### ETI ###
    -D Trilinos_ENABLE_EXPLICIT_INSTANTIATION=ON

    ### PACKAGES CONFIGURATION ###
    -D Trilinos_ENABLE_ALL_PACKAGES=OFF
    -D Trilinos_ENABLE_ALL_OPTIONAL_PACKAGES=OFF

    -D Trilinos_ENABLE_TESTS=OFF
    -D Trilinos_ENABLE_EXAMPLES=OFF

    -D Trilinos_ENABLE_Amesos2=ON
    -D Trilinos_ENABLE_Anasazi=ON
    -D Trilinos_ENABLE_Belos=ON
    -D Trilinos_ENABLE_Epetra=ON
    -D Trilinos_ENABLE_Ifpack2=ON
    -D Trilinos_ENABLE_MueLu=ON
    -D Trilinos_ENABLE_Stratimikos=ON
    -D Trilinos_ENABLE_Tpetra=ON
    -D Trilinos_ENABLE_Thyra=ON

    ### FORTRILINOS ###
    -D Trilinos_ENABLE_ForTrilinos=ON
        -D ForTrilinos_ENABLE_EXAMPLES=ON
        -D ForTrilinos_ENABLE_TESTS=ON
    )
cmake "${ARGS[@]}" $EXTRA_ARGS ..
```