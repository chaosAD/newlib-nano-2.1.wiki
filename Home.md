# Status
Successfully build under MinGW32 and Ubuntu.

# Building Newlib Nano under MinGW32 and Ubuntu
You will need `arm-none-eabi-gcc` toolchain to cross-compile. To build, [type](https://balau82.wordpress.com/2010/12/16/using-newlib-in-arm-bare-metal-programs/):

    > ./configure --target arm-none-eabi --disable-newlib-supplied-syscalls
    > make

On my system, it fails running `makeinfo` in `./etc/Makefile` because it is not installed. To overcome this, change `all: info` to `info` on line 66, to avoid building Newlib documentations. Anyway, they are not important.

# Installing GCC ARM Cross-Compiler

See [here](http://gnuarmeclipse.github.io/toolchain/install/) for installation guide.