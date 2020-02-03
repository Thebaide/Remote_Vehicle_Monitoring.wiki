# Software

## Embedded

The embedded firmware located in the Nucleo board is coded in C.\
The IDE is STM32CubeIDE. It is based on the ECLIPSE/CDT framework and GCC toolchain for the development, and GDB for the debugging.\
It integrates STM32CubeMX, which is a graphical configuration tool (pin settings, clock settings, third-party library integration, etc...).

The firmware should integrate a bootloader for FOTA (Firmware Over The Air) upgrade.\
Since the firmware does not require a lot of multitasking, the use of an embedded operation system is not mandatory.\
However, the firmware could implement time management functions and event management functions.


