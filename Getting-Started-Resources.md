# Raspberry Pi Pico
Working with the Pi Pico in C/C++ requires creating CMake based builds and learning about how the Pico SDK provides access to and configuration of its libraries.
1. [Getting started with C/C++ development for Pi Pico / RP2040](https://datasheets.raspberrypi.org/pico/getting-started-with-pico.pdf)
1. [Pico C/C++ SDK Documentation](https://datasheets.raspberrypi.org/pico/raspberry-pi-pico-c-sdk.pdf)
1. [Pico SDK Github Repo](https://github.com/raspberrypi/pico-sdk)
1. [Pico STDIO USB/UART Functionality](https://raspberrypi.github.io/pico-sdk-doxygen/group__pico__stdio.html)

# Arm Toolchain
The RP2040 is an ARM Cortex-M0+ microprocessor that uses the arm-none-eabi toolchain to compile firmware. Refer to the Getting started with C/C++ development guide above for how to configure development environments.
1. [arm-none-eabi Toolchain Downloads](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads)

# MicroPython
MicroPython is currently viewed as the example to work towards that achieves the same goals for Python that we're targeting for Vireo. MicroPython demonstrates several development considerations such as working with the Pico SDK via CMake and an approach for managing creating firmware / applications for various targets. The RP2040 ports for MicroPython also demonstrate Pico initialization and REPL functionality.

Of note for the target organization is the `ports` folder that contains various platforms which then contain various hardware configurations for those platforms.
1. [MicroPython Github Repo](https://github.com/micropython/micropython)
