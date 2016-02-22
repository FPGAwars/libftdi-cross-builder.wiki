![](https://github.com/bqlabs/libftdi-cross-builder/raw/master/doc/libftdi-logo.png)

# LibFTDI Cross-builder 

[Libftdi](http://www.intra2net.com/en/developer/libftdi/) is an **open source library** to talk to **FTDI** chips: FT232BM, FT245BM, FT2232C, FT2232D, FT245R, FT232H and FT230X including the popular bitbang mode. The library is linked with your program in userspace, no kernel driver required.

We will compiled it for Windows machines, from a Linux computer. The package **libftdi-windows-1.tar.gz** will be generated, as well as the **find_all.exe** program example for testing

# Cross-compiling the libusb library

It has been tested on a **Ubuntu 15.10** machine

Follow these steps:

* **Clone the libftdi-cross-builder repo**:
```
$ git clone https://github.com/bqlabs/libftdi-cross-builder.git
```

* **Enter into the libusb-cross-builder directory**:
```
$ cd libftdi-cross-builder
```

* **Execute the script fro cross-compiling**:
```
$ bash crossbuild.sh
```
After some time, the package **libftdi-windows-1.tar.gz** will be generated in working directory, as well as the **find_all.exe** testing program

# Testing on Windows 7

We will test the **find_all.exe** program. Copy it to your home in your windows 7 machine

## Running find_all.exe the first time

Execute the **find_all.exe** program. If there are **no FTDI devices connected**, you should get the following message:

```
C:\Users\smith>find_all
Number of FTDI devices found: 0
```

![](https://github.com/bqlabs/libftdi-cross-builder/raw/master/doc/ftdi-example-1.png)

If the **icestick board** (or any other ftdi device) **is connected** and the program is execute again, the following message will be obtained:

```
C:\Users\smith>find_all
Number of FTDI devices found: 1
Checking device: 0
ftdi_usb_get_strings failed: -4 (libusb_open() failed)
```

![](https://github.com/bqlabs/libftdi-cross-builder/raw/master/doc/ftdi-example-2.png)

We need to **install the drivers** in order to make it work correctly

## Driver installation
(**NOTE**: _I have not been able to make it work on a QEMU virtual machine. Only on real Window 7 machines_)

Connect the icestick board and open de device manager. 

![](https://github.com/bqlabs/libftdi-cross-builder/raw/master/doc/ftdi-example-1.png)

Under the category "**universal serial bus controllers**" you should see two new controllers: **USB serial converter A and B**

![](https://github.com/bqlabs/libftdi-cross-builder/raw/master/doc/ftdi-driver-2.png)

In the "**devices and printers**" panel you should see the new device "**Lattice FTUSB Interface cable**"

![](https://github.com/bqlabs/libftdi-cross-builder/raw/master/doc/ftdi-driver-3.png)

If you click on the device, you will see **all their properties**

![](https://github.com/bqlabs/libftdi-cross-builder/raw/master/doc/ftdi-driver-4.png)

We will use [Zadig](http://zadig.akeo.ie/), an opensource Windows application that installs generic USB drivers easily. You can download the executable from [this link](https://github.com/bqlabs/libftdi-cross-builder/raw/master/driver/zadig_2.2.exe). Execute Zadig

![](https://github.com/bqlabs/libftdi-cross-builder/raw/master/doc/ftdi-driver-5.png)

Initially no devices are listed. Select the **option** menu and click on the "**List all devices**"

![](https://github.com/bqlabs/libftdi-cross-builder/raw/master/doc/ftdi-driver-6.png)

In this example, **11 devices** have been found. Now click on the driver bar and select "**Lattice FTUSB Interface cable (Interface 0)**"

![](https://github.com/bqlabs/libftdi-cross-builder/raw/master/doc/ftdi-driver-7.png)

In the main windows the new device **Lattice FTUSB Interface cable (Interface 0)** is shown

![](https://github.com/bqlabs/libftdi-cross-builder/raw/master/doc/ftdi-driver-8.png)

Click on the arrows to select the **libusbK driver** 

![](https://github.com/bqlabs/libftdi-cross-builder/raw/master/doc/ftdi-driver-9.png)

and click on the **Replace Driver** button. The driver installation will start

![](https://github.com/bqlabs/libftdi-cross-builder/raw/master/doc/ftdi-driver-10.png)

After some time, the **installation is finished**. Press the close button

![](https://github.com/bqlabs/libftdi-cross-builder/raw/master/doc/ftdi-driver-11.png)

The **Zadig main windows** should be like this:

![](https://github.com/bqlabs/libftdi-cross-builder/raw/master/doc/ftdi-driver-12.png)

Go to the **device manager** to check that the driver is working. There **USB converter A** should have disappear and the new **Lattice FTUSB Interface Cable (Interface 0)** is a new device under the category **libusbK USB devices**

![](https://github.com/bqlabs/libftdi-cross-builder/raw/master/doc/ftdi-driver-13.png)

## Running find_all.exe program

Now it is time to test again the **find_all.exe** program. Open the command line interface an execute it. You should see the following output:

```
C:\Users\smith>find_all
Number of FTDI devices found: 1
Checking device: 0
Manufacturer: Lattice. Description: Lattice FTUSB Interface Cable
```

![](https://github.com/bqlabs/libftdi-cross-builder/raw/master/doc/ftdi-driver-14.png)

# Links





***

# Problems

Reading this:
https://www.ruby-forum.com/topic/3961426
It seems there is a window driver problem. They suggest to use the application libwdi to load the proper windows drivers

This application is located here:
https://github.com/pbatard/libwdi

# Notes

Connecting a zum board
```
$ lsusb | grep FT
Bus 001 Device 010: ID 0403:6001 Future Technology Devices International, Ltd FT232 USB-Serial (UART) IC
```
Information retrieved from a Linux host (ftdi example program)
```
$ ./find_all 
Number of FTDI devices found: 1
Checking device: 0
Manufacturer: FTDI, Description: FT232R USB UART
```

In windows (virtual machine) the same error than icestick is gotten:

```bash
smith@smith-PC ~
Number of FTDI devices found: 1
checking device: 0
ftdi_usb_get_strings failed: -4 (libusb_open() failed)
```

## Test 1: Adafruit instructions

I am going to follow these adafruits intructions:

https://learn.adafruit.com/adafruit-ft232h-breakout/windows-setup

* Step 1: Download the zadig software:

http://zadig.akeo.ie/

I download (update 2016.01.22) zadig for windows vista or later: zadig_2.2.exe  
I follow the instructions. I install the libusbK driver  
Then i run find_all again:

```
$ ./find_all.exe
Number of FTDI devices found: 1
Checking device: 0
Manufacturer: FTDI, Description: FT232R USB UART
```

GENIAL!!!!!!!!!!!!!!!!  :-)  

## Probando con icestick

Desconecto la zum y voy a probar lo mismo pero con la icestick

```
$ lsusb | grep FT
Bus 001 Device 011: ID 0403:6010 Future Technology Devices International, Ltd FT2232C Dual USB-UART/FIFO IC
```
Lanzamos máquina virtual:

```
$ bash windows.sh 1 11
```
Zadig is not able to find the device. There are no USB devices on the list to select. I tried to create a new one, with the 0403:6010 id but no luck :-(  

My only hope is to test it on a real winwos machine, just in case...

En ordenador real:

yeah! It seems to work. Zadig detect the ftdi. I've selected the libusbK driver. Then the find_all is executed sucessfully:

```
C:\Users\startic\find_all-static.exe
Number of FTDI devices found: 1
Checking device: 0
Manufacturer: Lattice. Description: Lattice FTUSB Interface Cable

C:\User\startic>
```
# Testing the iceprog cross-compilation

$ x86_64-w64-mingw32-gcc -MD -O0 -Wall -std=c99 -I $HOME/.win/include/libftdi1 -c -o iceprog.o iceprog.c  
$ x86_64-w64-mingw32-gcc -o iceprog.exe  iceprog.o  -static -L $HOME/.win/lib -L $HOME/.win/libusb/lib  -lftdi1 -lusb-1.0  

Yes!!!!  It works!!!!  I've upload the first .bin bitstream from windows to the icestick lattice, using only libre-software!!!!

```
C:\Users\startic> iceprog leds.bin
init...
cdone: high
reset..
cdone: low
flash ID: 0x20 0xBA 0x16 0x10 0x00 0x00 0x23 0x12 0x67 0x21 0x23 0x00 0x21 0x00 0x43 0x04 0x11 0x11 0x5F 0x7D
file size: 32220
erase 64kb sector at 0x000000..
programming..
reading..
VERIFY OK
cdone: high
Bye.

C:\Users\startic>
```


```


