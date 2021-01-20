This recipe's function is to move the Linux devicetree source (dts) file from the custom meta layer to the [${WORKDIR}](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-WORKDIR). Yocto will create a machine readable devicetree blob (dtb) version. It will then be combined with the SD card image as described in the previous section. Recall that the devicetree was defined in the my-custom-soc-board.conf MACHINE configuration file with the [KERNEL_DEVICETREE](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-KERNEL_DEVICETREE) variable.

The recipe will also specify Linux Kernel [configuration fragments](https://www.yoctoproject.org/docs/2.7.4/kernel-dev/kernel-dev.html#creating-config-fragments) to customize the Kernel build configuration.

Open the recipe socfpga_yocto_workshop/poky/meta-my-custom-soc-board/recipes-kernel/linux/[linux-altera-ltsi_4.14%.bbappend](https://github.com/arrow-socfpga/socfpga-workshop/blob/sockit_warrior_20.1/socfpga_yocto_workshop/meta-my-custom-soc-board/recipes-kernel/linux/linux-altera-ltsi_4.14%25.bbappend) in the default editor, gedit. a [.bbappend](https://www.yoctoproject.org/docs/2.7.4/dev-manual/dev-manual.html#using-bbappend-files) file will append its text to that of the .bb file with the same base filename

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/custom-kernel-recipe.png" width="1000" />

The following line extends the bitbake search path to the poky/meta-my-custom-soc-board/recipes-kernel/linux/[config](https://github.com/arrow-socfpga/meta-my-custom-soc-board/tree/warrior-sockit/recipes-kernel/linux/config) sub directory.

[FILESEXTRAPATHS_prepend](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-FILESEXTRAPATHS) := "${[THISDIR](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-THISDIR)}/config:"

The SRC_URI_append statement below only applies to the my-custom-soc-board MACHINE for the listed files. .cfg files are automatically identified as Linux Kernel [defconfig fragment files](https://www.yoctoproject.org/docs/2.7.4/kernel-dev/kernel-dev.html#creating-config-fragments). The contents of each listed .cfg file is appended to the Linux Kernel defconfig file which in turn defines which modules (drivers) are included with the build. 

[SRC_URI_append_my-custom-soc-board](http://www.embeddedlinux.org.cn/OEManual/src_uri_variable.html#id348230) +=   &nbsp;&nbsp;&nbsp;&nbsp;" \\<br/>

file://socfpga_cyclone5_my_custom_soc_board.dts \
file://socfpga-4.14-ltsi/cfg/altvipfb.cfg \
file://socfpga-4.14-ltsi/cfg/block.cfg \
file://socfpga-4.14-ltsi/cfg/cma.cfg \
file://socfpga-4.14-ltsi/cfg/configfs.cfg \
file://socfpga-4.14-ltsi/cfg/gpio-keys.cfg \
file://socfpga-4.14-ltsi/cfg/led-triggers.cfg \
file://socfpga-4.14-ltsi/cfg/usb-gadget.cfg \

The following line of code copies the Linux devicetree dts file to the dts source folder. 

cp ${TOPDIR}/../meta-my-custom-soc-board/recipes-kernel/linux/config/socfpga_cyclone5_my_custom_soc_board.dts ${S}/arch/${ARCH}/boot/dts <br/>

Review the [Linux Kernel Development Manual](https://www.yoctoproject.org/docs/2.7.4/kernel-dev/kernel-dev.html) for a more in depth understanding of Linux Kernel recipes.

<br><br>

__[Next Create Linux Root File System image configuration](Create-Linux-Root-File-System-image-configuration)__

__[Return to - Create u boot for the custom board](create-u-boot-for-the-custom-board)__