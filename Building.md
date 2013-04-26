The dispatcher provided by Intel only works on MS visual studio builds due the fact it is written in C++ and mingw64 isn't ABI and library compatible.
This set of build systems let you easily build a mingw-w64 one.

## Requirements

* MediaSDK drivers from Intel
* mingw-w64 toolchain
* autotools or cmake (pick your poison)

## Building using autotools

`# autoreconf -i`

`# ./configure --host=x86_64-w64-mingw32`

`# make -j`

`# make install DESTDIR=/usr/x86_64-w64-mingw32`
