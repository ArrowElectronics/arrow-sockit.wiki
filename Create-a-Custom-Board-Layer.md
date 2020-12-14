# Overview

This section will describe the constituent parts required in order to boot a Custom board based on an Intel Cyclone V SoC FPGA. The reader will learn how to create a custom Yocto layer for this purpose. The Arrow SoCKit development kit will be designated the custom board and this portion of the workshop will use it for that purpose.

The workshop will provide the source files for the custom BSP and explain their purpose and implementation. It is recommended that the reader supplement this by reviewing sections of the [Yocto Project Board Support Package (BSP) Developer's Guide.](https://www.yoctoproject.org/docs/2.7.4/bsp-guide/bsp-guide.html)

# Table of Contents
1. [Requirements for Booting a custom SoC FPGA board](#requirements-for-booting-a-custom-soc-fpga-board)
2. [Get the custom layer source files](#get-the-custom-layer-source-files)
3. [Review custom MACHINE configuration](#review-custom-machine-configuration)
4. [Review FPGA configuration recipe](#review-fpga-configuration-recipe)
4. [Review custom u-boot recipe](#review-custom-u-boot-recipe)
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
| recipes-images| bitbake build recipes |
| recipes-kernel| Linux Kernel recipes |
| wic| SD Card image partition definition |

<br><br>

# Review custom MACHINE configuration

The MACHINE configuration file defines the following

1. custom MACHINE name
2. u-boot build configuration
3. SD card image
4. extlinux.conf boot configuration


Open the file meta-my-custom-soc-board/conf/machine/my-custom-soc-board.conf in the default editor, gedit.

## Create a custom MACHINE name

[KMACHINE](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-KMACHINE) = "my-custom-soc-board" defines the MACHINE name. This is the MACHINE name that will be referenced the build/conf/local.conf.

## Select a u-boot build configuration

[UBOOT_CONFIG](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-UBOOT_CONFIG) ??= "my-custom-soc-board" selects the u-boot build configuration. This is defined in the socfpga.inc file in the include sub-directory. This will be examined in more detail in the  [Review custom u-boot recipe](#review-custom-u-boot-recipe) section.

## Define SD card image

Yocto creates an complete SD card image file for the user. The image is created with FAT, binary and Linux EXT4 partition types. The partitions are specified by the following lines in the my-custom-soc-board.conf file and the contents of the sdimage-cyclone5-arria5.wks [wic kickstart file](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#ref-kickstart).

[WKS_FILE](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-WKS_FILE) ?= "sdimage-cyclone5-arria5.wks"<br/>
[IMAGE_FSTYPES](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-IMAGE_FSTYPES) +="wic"<br/>

The partition specifics are listed in the sdimage-cyclone5-arria5.wks file which is located in the wic sub-directory. The contents are listed below

\# short-description: Create an SD card image for the Cyclone 5 and Arria 5 SoCs<br/>
\# long-description: Create an SD card image for the Cyclone 5 and Arria 5 SoCs.<br/>
\# Boot files are located in the first vfat partition and u-Boot is located in<br/>
\# the second partition. The Linux rootfs is located in the third partition<br/>

[part](https://pykickstart.readthedocs.io/en/latest/kickstart-docs.html#part-or-partition) --source bootimg-partition --ondisk mmcblk -fstype=vfat --label boot --active --align 4 --size 16<br/>
part --source rawcopy --sourceparams="file=u-boot-with-spl.sfp" --ondisk mmcblk --system-id=a2 --align 4<br/>
part / --source rootfs --ondisk mmcblk --fstype=ext4 --label root --align 4<br/>

### FAT partition contents

The following lines in the my-custom-soc-board.conf file define the contents of the FAT partition.

[IMAGE_BOOT_FILES](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-IMAGE_BOOT_FILES) ?= "<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;${FPGA_CONFIG}<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;${[KERNEL_DEVICETREE](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-KERNEL_DEVICETREE)}<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;${[KERNEL_IMAGETYPE](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-KERNEL_IMAGETYPE)}<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;extlinux.conf;extlinux/extlinux.conf<br/>

A snapshot of the partition contents is shown below.

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/sd_card_contents.png" width="600" /><br/><br/>

| __Name__ | __Description__ |
| --- | --- |
| extlinux sub-directory containing the extlinux.conf file| u-boot boot configuration file |
| socfpga_cyclone5_my_custom_soc_board.dtb| Linux flattened devicetree file |
| soc_system.rbf| FPGA configuration Raw Binary File |
| zImage| Linux kernel |<br/>

 
## Define a boot configuration

u-boot can be configured to use the EXTLINUX boot methodology. Yocto automatically creates an extlinux.conf bootloader configuration file. This configuration file provides u-boot with the names and locations of the files needed to boot Linux. For more information examine the section titled "Boot Configuration Files" in the [u-boot README.distro file](https://gitlab.denx.de/u-boot/u-boot/raw/master/doc/README.distro)

__extlinux.conf__ is created by Yocto based on the following portion of the my-custom-soc-board.conf file utilizing the [uboot-extlinux-config.bbclass](https://github.com/openembedded/openembedded-core/blob/master/meta/classes/uboot-extlinux-config.bbclass)

UBOOT_EXTLINUX ?= "1"<br/>
UBOOT_EXTLINUX_LABELS ?= "default"<br/>
UBOOT_EXTLINUX_DEFAULT_LABEL ?= "my custom soc board"<br/>

UBOOT_EXTLINUX_FDT_default ?= "../socfpga_cyclone5_my_custom_soc_board.dtb"<br/>
UBOOT_EXTLINUX_ROOT_default ?= "root=/dev/mmcblk0p3"<br/>
UBOOT_EXTLINUX_MENU_DESCRIPTION_default ?= "my custom soc board"<br/>
UBOOT_EXTLINUX_KERNEL_IMAGE_default ?= "../${KERNEL_IMAGETYPE}"<br/>
UBOOT_EXTLINUX_FDTDIR_default ?= "../"<br/>
UBOOT_EXTLINUX_KERNEL_ARGS_default ?= "rootwait rw earlycon"<br/>

This is a listing of the resultant extlinux.conf configuration file Yocto will create for the custom board

__\#Generic Distro Configuration file generated by OpenEmbedded<br/>
LABEL my custom soc board<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KERNEL ../zImage<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FDT ../socfpga_cyclone5_my_custom_soc_board.dtb<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;APPEND root=/dev/mmcblk0p3 rootwait rw earlycon console=${console},${baudrate}<br/>__

# Review FPGA configuration recipe

This recipe's function is to move the FPGA Configuration RBF file from the custom meta layer to a build/tmp/deploy/images/<MACHINE> folder. It will then be combined into the SD card image as described in the previous section

Open the recipe meta-my-custom-soc-board/recipes-bsp/rbf/my-custom-soc-board-rbf.bb in the default editor, gedit. The following line extends the bitbake search path to the meta-my-custom-soc-board/recipes-bsp/rbf/files sub directory.

[FILESEXTRAPATHS_prepend](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-FILESEXTRAPATHS) := "${[THISDIR](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-THISDIR)}/files:"

The SRC_URI variable indicates that the RBF file is located in the files sub-directory

[SRC_URI](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-SRC_URI) =   &nbsp;&nbsp;&nbsp;&nbsp;" \\<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;file://soc_system.rbf \\<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"<br/>

The following lines of code create an intermediary images/MACHINE directory and install the RBF file there. The file is then copied to the build/tmp/deploy/images/<MACHINE> folder. 

install -d ${D}/images/${MACHINE}/<br/>
install -m 0777 ${[WORKDIR](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-WORKDIR)}/soc_system.rbf ${D}/images/${MACHINE}/<br/>
cp ${WORKDIR}/soc_system.rbf ${[DEPLOY_DIR](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-DEPLOY_DIR)}/images/${MACHINE}/<br/>

The RBF file was [created previously](https://github.com/ArrowElectronics/arrow-sockit/wiki/Creating-top-level-design) by the reader.

__Copy the soc_system.rbf file to the meta-my-custom-soc-board/recipes-bsp/rbf/files sub directory.__

path/intel_trn/hdl/projects/arrow_ghrd/partial_source/output_files


# Review custom u-boot recipe

## Generate custom u-boot source code

ARM processors most commonly use u-boot as the bootloader of choice. u-boot is an open source bootloader and is available on github.

The SoC FPGA HPS section is customized based on Platform Designer selections. This was described in the section [Creating Processor System](https://github.com/ArrowElectronics/arrow-sockit/wiki/Creating-Processor-System) in the [Custom SoC FPGA Workshop](https://github.com/ArrowElectronics/arrow-sockit/wiki/Custom-SoC-FPGA-Workshop).

The section described below is [derived from the Rocketboards Building Bootloader page](https://rocketboards.org/foswiki/Documentation/BuildingBootloader#Cyclone_V_SoC_45_Boot_from_SD_Card)

Quartus creates a hps_isw_handoff folder during compilation. This folder includes the HPS customization information that u-boot requires in order to build a  bootloader for the custom board. These include

* HPS Peripheral selections and pin muxing
* HPS clock settings
* SDRAM selections

For Cyclone V SoC and Arria V SoC, the handoff information created by Quartus compilation comes in several formats: C source code, XML and binary files. Bsp-editor takes this information and turns it into source code which is used to build u-boot. 

The diagram below shows the typical u-boot build flow for Cyclone V SoC FPGAs. The following steps will describe how to use the bsp-editor and qts_filter to create the two Source Code flow blocks. The rest of the u-boot build will be done by yocto using recipes created for this purpose.

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/cv-new-flow.png" width="800" />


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



