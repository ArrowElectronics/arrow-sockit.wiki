# Overview

This section will describe the constituent parts required in order to boot a Custom board based on an Intel Cyclone V SoC FPGA. The reader will learn how to create a custom Yocto layer for this purpose. The Arrow SoCKit development kit will be designated the custom board and this portion of the workshop will use it for that purpose.

The workshop will provide the source files for the custom BSP and explain their purpose and implementation. It is recommended that the reader supplement this by reviewing sections of the Yocto Reference and Developers manuals.

# Requirements for Booting a custom SoC FPGA board

ARM-based SoC processor systems require the following in order to boot to the Linux prompt

1. Bootloader
2. Linux Devicetree
3. Linux Kernel with loadable drivers
4. Linux Roof File System (rootfs)

The custom Yocto Layer will provide recipes to customize all four of these requirements.