### Dependencies
Before building musl-libc for ECO32 make sure you have done the following steps:

* Building Binutils for ECO32
* Building at least stage 1 GCC for ECO32

GCC and Binutils are required to build musl-libc from source.

### Building musl for ECO32

First download the source.

Now from the top-level source directory musl-libc can be configured configured following command:

```
./configure CROSS_COMPILE=<toolchain-prefix> --prefix=/path/where/to/install --target=eco32 --disable-shared
```
After configuration musl-libc can be build:
```
make
```
To finally install musl-libc to the path chosen in --prefix use:
```
make install
```