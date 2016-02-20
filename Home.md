Welcome to the libftdi-cross-builder wiki!

TODO

[Libftdi](http://www.intra2net.com/en/developer/libftdi/)  

# Normal compilation


$ sudo apt-get install cmake libusb-1.0-0-dev build-essential git-core  
$ git clone git://developer.intra2net.com/libftdi  
$ cd libftdi  
$ mkdir build  
$ cd build  
$ cmake ..  
$ cd examples  

``` bash 
$ ./find_all  
Number of FTDI devices found: 0
```
(icestick inserted)

```bash
$ ./find_all
Number of FTDI devices found: 1
Checking device: 0
Manufacturer: Lattice, Description: Lattice FTUSB Interface Cable
```

# Cross compilation

$ sudo apt-get install mingw-w64 mingw-w64-tools

$ cmake  -DCMAKE_TOOLCHAIN_FILE=toolchain-mingw32.cmake  -DCMAKE_INSTALL_PREFIX="$HOME/.win"  ..

Compiling the example (find_all):

x86_64-w64-mingw32-gcc find_all.c -o find_all.exe -I ../src -L $HOME/.win/lib -L $HOME/.win/libusb/lib -static -lftdi1 -lusb-1.0

