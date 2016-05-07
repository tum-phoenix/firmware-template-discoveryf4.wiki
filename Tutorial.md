Welcome to the Firmware Tutorial using a STM32 Discovery F4 Board. We will introduce you how to install the required tools, build a firmware and flash that onto the device.

# Requirements
In order to follow this tutorial you should have a somewhat recent version of either **Mac OS X** or **Ubuntu Linux**. Other OSes might or might not work, but you are free to try. In order to test the firmware, you need a [STM32 Discovery F4 board](http://www2.st.com/content/st_com/en/products/evaluation-tools/product-evaluation-tools/mcu-eval-tools/stm32-mcu-eval-tools/stm32-mcu-discovery-kits/stm32f4discovery.html)

# Tool Installation
## Compiler Toolchain
We use the [GCC ARM Embedded](https://launchpad.net/gcc-arm-embedded/) compiler toolchain, which is the standard toolchain for ARM development

**Ubuntu**

    sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa
    sudo apt-get update
    sudo apt-get install git make cmake build-essential    
    sudo apt-get install gcc-arm-embedded

**Mac OS X**

If you haven't installed [Homebrew](http://brew.sh) yet, then please do so now. It will help you alot installing all kinds of tools you use constantly.

    brew install https://github.com/nitsky/homebrew-stm32/raw/master/arm-none-eabi-gcc.rb
    brew install git cmake

## Flashing Utility
We use OpenOCD to flash the build firmware onto the device

**Ubuntu**

    sudo apt-get install openocd

**Mac OS X**

    brew install openocd

# Firmware template
We have prepared a firmware template for the discovery board with a lot of pre-configured peripherals to test out everything. In order to obtain all the files, you need a GitHub account and be member of the @tum-phoenix organization. If you do not yet have an account, please register and send is your username.

# Get template
    git clone https://github.com/tum-phoenix/firmware-template-discoveryf4.git firmware_test
    cd firmware_test
    git branch my_firmware
    git checkout my_firmware
    git submodule update --init

Please enter your GitHub username and password when asked.

## Build firmware

Now you can build the firmware for the first time. We need to create a build directory, run the build tool (CMake) and can the compile and link everything.

    mkdir build
    cd build
    cmake ..
    make

You should see that everything compiles smoothly and a few files are created in the build directory.

## Flash firmware 

Now you can *flash* the firmware onto the Discovery board. Please connect the board with the Mini-USB connector to your computer.

Within the build-folder (`build`) please run the following:

    ../flash discoveryf4.elf

You should see something like this:

    ** Programming Started **
    auto erase enabled
    Info : device id = 0x10016413
    Info : flash size = 1024kbytes
    target state: halted
    target halted due to breakpoint, current mode: Thread 
    xPSR: 0x61000000 pc: 0x20000042 msp: 0x20020000
    wrote 49152 bytes from file CC2016.elf in 2.198254s (21.836 KiB/s)
    ** Programming Finished **
    ** Verify Started **
    target state: halted
    target halted due to breakpoint, current mode: Thread 
    xPSR: 0x61000000 pc: 0x2000002e msp: 0x20020000
    target state: halted
    target halted due to breakpoint, current mode: Thread 
    xPSR: 0x61000000 pc: 0x2000002e msp: 0x20020000
    verified 40256 bytes in 0.514591s (76.396 KiB/s)
    ** Verified OK **
    ** Resetting Target **


Press the black button in order to ensure that the device is resetted and boots freshly from the flashed firmware. You will notice that the device appears to be dead without any LED flashing. We will fix that now.

## LEDs

First, we want to flash one of the LEDs on the board to check whether the board is alive (we call that a heartbeat).
An LED device has already been configured for all 4 Leds, named `red`, `green`, `blue` and `orange`.

Go to the file `core/src/core.cpp` and write the following where `// TODO: INSERT YOUR CODE HERE` is written:

    red.toggle();

Re-compile using make and then flash again.
