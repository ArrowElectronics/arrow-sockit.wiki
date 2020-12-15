# Table of Contents

1. [Typical HPS Boot Flow](#typical-hps-boot-flow)
1. [HPS customization and u-boot](#hps-customization-and-u-boot)
1. [Source code file structure for u-boot](#source-code-file-structure-for-u-boot)
1. [Add a Custom Board to u-boot](#add-a-custom-board-to-u-boot)
1. [Generate u-boot Custom Board source code based on the Quartus Handoff folder](#generate-u-boot-custom-board-source-code-based-on-the-quartus-handoff-folder)


# Typical HPS Boot Flow

Complex application class processors, such as the Cortex-A9 found in the Cyclone V SoC FPGA, require a [bootloader](https://en.wikipedia.org/wiki/Das_U-Boot) to boot from reset.

The HPS boot flow includes the following stages:

1. Boot ROM
1. Preloader
1. U-Boot
1. Linux
1. Application

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/cv_hps_boot_flow.png" width="600" /><br/><br/>


The following table presents a short description of the different boot stages:

| __Stage__ | __Description__ |
| --- | --- |
| Boot ROM | Performs minimal configuration and loads Preloader into 64KB OCRAM |
| Preloader | Configures clocks, IO, pinmuxing, brings up SDRAM and loads U-Boot into SDRAM |
| U-Boot | Configures FPGA, loads Linux kernel |
| Linux | Operating system |
| Application | User application |

For more information, please refer to [HPS SoC Boot Guide - Cyclone V SoC Development Kit](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/an/an709.pdf) and [Cyclone V Hard Processor System Technical Reference Manual (Booting and Configuration chapter)](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_54001.pdf).

# HPS customization and u-boot

ARM processors most commonly use u-boot as the bootloader of choice. u-boot is an open source bootloader and is available on github. The current version of u-boot includes the Preloader stage described in the section above.

The SoC FPGA HPS section is customized based on Platform Designer selections. This was described in the section [Creating Processor System](https://github.com/ArrowElectronics/arrow-sockit/wiki/Creating-Processor-System) in the [Custom SoC FPGA Workshop](https://github.com/ArrowElectronics/arrow-sockit/wiki/Custom-SoC-FPGA-Workshop).

The section described below is [derived from the Rocketboards Building Bootloader page](https://rocketboards.org/foswiki/Documentation/BuildingBootloader#Cyclone_V_SoC_45_Boot_from_SD_Card)

Quartus creates a hps_isw_handoff folder during compilation. This folder includes the HPS customization information that u-boot requires in order to build a  bootloader for the custom board. These include

* HPS Peripheral selections and pin muxing
* HPS clock settings
* SDRAM selections

For Cyclone V SoC and Arria V SoC, the handoff information created by Quartus compilation comes in several formats: C source code, XML and binary files. bsp-editor takes this information and turns it into source code which is used to build u-boot. qts_filter, in turn, takes the handoff information and the output of bsp-editor and creates board specific c source code for u-boot.

The diagram below shows the typical u-boot build flow for Cyclone V SoC FPGAs. A later section will describe how to use the bsp-editor and qts_filter to create the two Source Code flow blocks. The rest of the u-boot build will be done by yocto using recipes created for this purpose.

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/cv-new-flow.png" width="800" />

# Source code file structure for u-boot

It is useful to examine the file structure of u-boot. The reader will see which sections will be modified in order to add a new custom board. The following image shows the general directory structure of u-boot source code

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/u-boot-folder.png" width="600" />

# Add a Custom Board to u-boot

# Generate u-boot Custom Board source code based on the Quartus Handoff folder

### Open an SoC EDS Embedded shell

Open an Embedded shell. Source the embedded_command_shell script

        $ ~/intelFPGA/20.1/embedded/embedded_command_shell.sh

Copy the [partial source folder](https://github.com/ArrowElectronics/arrow-sockit/wiki/Creating-top-level-design) to this folder.

        $ cd <path>/my_yocto_project

        $ cp -R <path to partial_project> ./

### Generate source code with the bsp-editor

        $ cd partial_source && mkdir -p software/bootloader

Run bsp-create-settings with no user options to convert the handoff data into source code

        $ bsp-create-settings --type spl --bsp-dir software/bootloader --preloader-settings-dir "hps_isw_handoff/sockit_ghrd_hps_0" --settings software/bootloader/settings.bsp

### Retrieve the qts-filter utility

        $ cd software/bootloader

        $ git clone -b socfpga_v2020.07 https://github.com/altera-opensource/u-boot-socfpga

        $ cd u-boot-socfpga

### Generate source code with the qts-filter

Create a custom board folder

        $ mkdir board/my-custom-soc-board && mkdir board/my-custom-soc-board/qts

Run the qts_filter to take the sources from the handoff folder and the ones generated by bsp-create-settings, format them appropriately, and copy them to the u-boot qts source code folder in the custom layer.

        $ ./arch/arm/mach-socfpga/qts-filter.sh cyclone5  ../../../ ../ ../../../../poky/meta-my-custom-soc-board/recipes-bsp/u-boot/files/my-custom-soc-board/qts/
