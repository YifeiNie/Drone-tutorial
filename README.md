## This repo is used for Betaflight autopilot
## Toolchain
### Ubuntu
- Download [gcc-arm-none-eabi](https://developer.arm.com/downloads/-/gnu-rm)
  - Add `PATH=your/path/to/gcc-arm-none-eabi-10.3-2021.10/bin:$PATH` to ~/.bashrc after unzip
  - Use `arm-none-eabi-gcc --version` and `arm-none-eabi-gdb --version` to check the installation
  - Make your gdb is ok, if there is an error while loading shared libraries: libncurses.so.5, use `sudo apt install apt-file`, `sudo apt-file update`, `sudo apt-file find libncurses.so.5`, `sudo apt install libncurses5`, `sudo apt install libncurses*` to solve
### Windows
- Download [MinGW](https://zenlayer.dl.sourceforge.net/project/mingw/Installer/mingw-get-setup.exe?viasf=1)
  - Install package as follows  
  <img src="./docs/test.png"  width="600" /> <br>
  - Add the path of the `bin` folder to the environment variable  
  - Rename `mingw32-make.exe`as`make.exe`
- Download cross compiler [arm-none-eabi-gcc](https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads)(arm-gnu-toolchain-13.3.rel1-mingw-w64-i686-arm-none-eabi.zip)
  - Unzip and add the path of the `bin` folder to the environment variable
## Compile
- Change the gcc version and some other config codes in `Makefile` and `./make/tools.mk`
- Use make TARGET='YOUR FCU TYPE' like `make TARGET=STM32H743` for Kakute H7 mini v1.3 FCU
- The binary file is at `./obj` and `./obj/main`
## Debug on chip (Use ST-Link)
### Hareware 
- Since BF_firmare runs on your FCU instead of your computer, so we need a debugger to connect FCU and computer to achieve programme flashing and breakpoint debugging, the debugger named ST-Link is as follow (We strongly recommend purchasing the official version to prevent situations where the serial number cannot be recognized)  
  <img src="./docs/test3.jpeg"  width="200" /> <br>
- Your FCU **MUST** have swd pad and screen printing near the pad or you have strong enough flying wire skills to directly lead out from the chip  
  <img src="./docs/test2.jpeg"  width="200" />
- Kakute H7 mini V1.3 has circular solder pads for swd and clk, but due to the factory sealant covering the silk screen, it needs to be checked silk screen on [this picture](https://holybro.com/products/kakute-h7-mini?srsltid=AfmBOopQRw1KIN5Lnj4rQ2e0Kef_wdhfmZTv2MfyrsoiOgx2q2P49brE) Determine which pad corresponds to it
### Ubuntu
- Install [ST-Link driver](https://github.com/stlink-org/stlink/releases/tag/v1.8.0)
- Use apt install `sudo apt-get install build-essential pkg-config autoconf automake libtool libusb-dev libusb-1.0-0-dev libhidapi-dev`, `sudo apt-get install libtool libsysfs-dev` and `sudo apt install libgpiod-dev`
- Use [source code](https://security.ubuntu.com/ubuntu/pool/universe/libj/libjaylink/) install libjaylink_0.2.0.orig.tar.xz, after downloading and decompressing, install the dependency based on the README in the folder  
- Use [source code](https://github.com/openocd-org/openocd/tree/master) install openocd 0.12.0 (because ubuntu20.04 use apt will install version-0.10.0 which does not support STM32H743)
  - Then use `sudo ./bootstrap`, `sudo ./configure --enable-jlink --enable-cmsis-dap --enable-stlink --enable-bitbang`
  - Then make and install, the default installation path is `/usr/local/bin/openocd`
- Use vscode to debug, the `launch.json` template is shown in .vscode folder in this repo
- Change Makefile, DEBUG type is `DEBUG ?= INFO` and then compile
- Install extension named `Cortex-Debug`, connect ST-Link, flash programme and then we can use break point to debug this firmware
### Windows
- Almost like Ubuntu, remember to add environment path manually
## Flashing
- You can use [Betaflight Configurator](https://betaflight.com/download) to flash (firmware user recommended!)
- You can also use [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html) to flash (developer recommended!)
## Secondary development
- There is a brief introduction and develop guidance (in Chinese) in `./src/main/offboard/README.md`