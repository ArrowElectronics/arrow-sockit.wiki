# Overview

This section will describe the constituent parts required in order to boot a Custom board based on an Intel Cyclone V SoC FPGA. The reader will learn how to create a custom Yocto layer for this purpose. The Arrow SoCKit development kit will be designated the custom board and this portion of the workshop will use it for that purpose.

The workshop will provide the source files for the custom BSP and explain their purpose and implementation. It is recommended that the reader supplement this by reviewing sections of the Yocto Reference and Developers manuals.

# Requirements for Booting a custom SoC FPGA board

ARM-based SoC processor systems require the following in order to boot to the Linux prompt

1. FPGA Configuration Image file
2. Bootloader
2. Linux Devicetree
3. Linux Kernel with loadable drivers
4. Linux Roof File System (rootfs)

The custom Yocto Layer will provide recipes to customize all five of these requirements.

# Get the Custom Layer source files

git clone etc etc

# Bootloader

ARM processors most commonly use uboot as the bootloader of choice. uboot is an open source bootloader and is available on github.

The SoC FPGA HPS section is customized based on Platform Designer selections. This was described in the section [Creating Processor System](https://github.com/ArrowElectronics/arrow-sockit/wiki/Creating-Processor-System) in the [Custom SoC FPGA Workshop](https://github.com/ArrowElectronics/arrow-sockit/wiki/Custom-SoC-FPGA-Workshop).

## Generate custom uboot source code

The section described below is [derived from the Rocketboards Building Bootloader page](https://rocketboards.org/foswiki/Documentation/BuildingBootloader#Cyclone_V_SoC_45_Boot_from_SD_Card)

Quartus creates a handoff folder during compilation. This folder includes the HPS customization information that uboot requires in order to build a  bootloader for the custom board. These include

* HPS Peripheral selections and pin muxing
* HPS clock settings
* SDRAM selections

For Cyclone V SoC and Arria V SoC, the handoff information created by Quartus compilation comes in several formats: C source code, XML and binary files. Bsp-editor takes this information and turns it into source code which is used to build U-Boot. 

The diagram below shows the typical uboot build flow for Cyclone V SoC FPGAs. The following steps will describe how to use the bsp-editor and qts_filter to create the two Source Code flow blocks. The rest of the uboot build will be done by yocto using recipes created for this purpose.

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/cv-new-flow.png" width="800" />

### Generate source code with the bsp-editor

### Generate source code with the qts-filter

### Move the files to the custom layer bsp

