# Overview

This section will describe the constituent parts required in order to boot a Custom board based on an Intel Cyclone V SoC FPGA. The reader will learn how to create a custom Yocto layer for this purpose. The Arrow SoCKit development kit will be designated the custom board and this portion of the workshop will use it for that purpose.

The workshop will provide the source files for the custom BSP and explain their purpose and implementation. It is recommended that the reader supplement this by reviewing sections of the [Yocto Project Board Support Package (BSP) Developer's Guide.](https://www.yoctoproject.org/docs/2.7.4/bsp-guide/bsp-guide.html)

# Table of Contents
1. [Requirements for Booting a custom SoC FPGA board](#requirements-for-booting-a-custom-soc-fpga-board)
2. [Get the custom layer source files](#get-the-custom-layer-source-files)
3. [Review custom MACHINE configuration](review-custom-machine-configuration)
4. [Review FPGA configuration recipe](review-fpga-configuration-recipe)
4. [Create u-boot for the custom board](https://github.com/ArrowElectronics/arrow-sockit/wiki/Create-u-boot-for-the-custom-board)
5. [Create Linux Kernel recipe](#generate-custom-u-boot-source-code)
6. [Create Linux Root File System image configuration](#generate-custom-u-boot-source-code)
7. [Create custom SD card wic image configuration](#generate-custom-u-boot-source-code)


# Requirements for Booting a custom SoC FPGA board

ARM-based SoC processor systems require the following in order to boot to the Linux prompt

1. FPGA Configuration Image file
2. u-boot Bootloader
2. Linux Devicetree
3. Linux Kernel with loadable drivers
4. Linux Root File System (rootfs)

The custom Yocto Layer will provide recipes to customize all five of these requirements.


# Get the custom layer source files

Clone the meta-my-custom-soc-board layer.

        $ cd <path>/my_yocto_project/poky

        $ git clone https://github.com/ArrowElectronics/arrow-sockit -b warrior

## Examine the custom layer directory structure

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/custom-layer-structure.png" width="800" />

<br><br>

| __Sub-directory__ | __Description__ |
| --- | --- |
| conf| custom Machine definition |
| recipes-bsp| BSP recipes for u-boot and FPGA configuration|
| recipes-images| rootfs build recipes |
| recipes-kernel| Linux Kernel recipes |
| wic| SD Card image partition definition |

<br><br>

__[Next Review custom MACHINE configuration](https://github.com/ArrowElectronics/arrow-sockit/wiki/review-custom-machine-configuration)__

__[Return to - Customizing your Build for Specific Hardware](https://github.com/ArrowElectronics/arrow-sockit/wiki/Customizing-your-Build-for-Specific-Hardware)__




