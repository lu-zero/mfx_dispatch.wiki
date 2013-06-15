You can see the work in progress integration effort on github.com/lu-zero/libav/tree/qsv

## Building
`./configure --enable-qsv --cross-prefix=x86_64-w64-mingw32- --enable-memalign-hack --target-os=mingw32 --arch=x86_64` --extra-libs=-lsupc++

## Running
Currently only qsv h264 support is implemented

`./avconv -c:v h264_qsv -i test-file -f null -`
