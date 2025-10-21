# Installing third-party libraries required by MUSIC2

MUSIC2 requires a local installation of the [FFTW3 (Fastest Fourier Transform in the West v3)](http://www.fftw.org) and [GSL (GNU Scientific Library)](https://www.gnu.org/software/gsl/) libraries for its basic functionality. These are very common libraries and are usually found pre-installed at many scientific computing facilities. For full performance, we recommend to install the multi-threaded and MPI versions of FFTW3.

In addition, the [HDF5 (Hierarchical Data Format Library v5)](https://www.hdfgroup.org/solutions/hdf5/) can be installed. Note that many output formats will be unavailable if the HDF5 library is not installed. 

The user will be guided through the necessary steps to perform a user-level installation of all these libraries in what follows. Often these libraries are already available on a system and can be loaded as modules.

## CMake 
The MUSIC2 build system is based on CMake, which should be preinstalled on your system. You can manually installed from [the website](https://cmake.org). Please follow the instructions given there.

## Installing FFTW version 3 (required)
The library should be installed for multi-threaded machines to allow highest performance on multi-core processors. In order to download and install the library follow these steps:

* Download the source code of the library in version 3.x from the [website](http://www.fftw.org) - or follow [this direct link](http://fftw.org/fftw-3.3.8.tar.gz).

* Open a terminal and expand the gzipped tar archive.

* Run the configure script with the following parameters:.
```
$ ./configure --prefix=$HOME/local/ --enable-threads --enable-mpi
```
where '$HOME/local' will install the library into a directory 'local' inside of your home directory. You should set this to a directory that exists and where you are allowed to write files. Add '--enable-float' if you want to compile for single precision; omit it if you want to compile for double precision.Omit  '--enable-threads' if you do not want to compile the multi-threaded version of the library.

* Compile and install the library
```
$ make install
```

* If you want to install both the single and double precision versions, repeat from step 3 and omit/add '--enable-float' when configuring in step 3 in order to compile also for double/single precision.

### Installing GSL (required)
MUSIC requires the GNU scientific library (GSL) to compute integrals and generate random numbers. To download and install the library, follow these steps:
* Download the source code of the library [from the website](http://www.gnu.org/software/gsl/).
Open a terminal and expand the gzipped tar archive.

* Run the configure script with the following parameters:.
```
$ ./configure --prefix=$HOME/local/
```
where '$HOME/local' will install the library into a directory “local” inside of your home directory. You should set this to a directory that exists and where you are allowed to write files.

* Compile and install the library
```
$ make install
```

### Installing HDF5 (optional)
Some MUSIC output plug-ins - such as ENZO, Arepo and the MUSIC generic format - require the Hierarchical Data Format v.5 (HDF5).