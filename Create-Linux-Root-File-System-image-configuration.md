https://www.yoctoproject.org/docs/2.7.4/dev-manual/dev-manual.html#usingpoky-extend-customimage-custombb

[For reference this is a good article to read describing custom yocto images.](https://hub.mender.io/t/how-to-create-custom-images-using-yocto-project/902)


<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/core-image.png" width="800" />

This recipe's function is to move the Linux devicetree source (dts) file from the custom meta layer to the [${WORKDIR}](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-WORKDIR). Yocto will create a machine readable devicetree blob (dtb) version. It will then be combined with the SD card image as described in the previous section. Recall that the devicetree was defined in the my-custom-soc-board.conf MACHINE configuration file with the [KERNEL_DEVICETREE](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-KERNEL_DEVICETREE) variable.

The recipe will also specify Linux Kernel [configuration fragments](https://www.yoctoproject.org/docs/2.7.4/kernel-dev/kernel-dev.html#creating-config-fragments) to customize the Kernel build configuration.

Open the recipe meta-my-custom-soc-board/recipes-kernel/linux/linux-altera-ltsi_4.14%.bbappend in the default editor, gedit. The following line extends the bitbake search path to the meta-my-custom-soc-board/recipes-kernel/linux/config sub directory.

[FILESEXTRAPATHS_prepend](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-FILESEXTRAPATHS) := "${[THISDIR](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-THISDIR)}/config:"

The SRC_URI_append statement below only applies to the my-custom-soc-board MACHINE for the listed files. .cfg files are automatically identified as Linux Kernel defconfig fragment files. The contents of each listed .cfg file is appended to the Linux Kernel defconfig file which in turn defines which modules (drivers) are included with the build. 

[SRC_URI_append_my-custom-soc-board](http://www.embeddedlinux.org.cn/OEManual/src_uri_variable.html#id348230) +=   &nbsp;&nbsp;&nbsp;&nbsp;" \\<br/>

file://socfpga_cyclone5_my_custom_soc_board.dts \
file://socfpga-4.14-ltsi/cfg/altvipfb.cfg \
file://socfpga-4.14-ltsi/cfg/block.cfg \
file://socfpga-4.14-ltsi/cfg/cma.cfg \
file://socfpga-4.14-ltsi/cfg/configfs.cfg \
file://socfpga-4.14-ltsi/cfg/gpio-keys.cfg \
file://socfpga-4.14-ltsi/cfg/led-triggers.cfg \
file://socfpga-4.14-ltsi/cfg/usb-gadget.cfg \

The following line of code copies the dts file to the dts source folder. 

cp ${TOPDIR}/../meta-my-custom-soc-board/recipes-kernel/linux/config/socfpga_cyclone5_my_custom_soc_board.dts ${S}/arch/${ARCH}/boot/dts <br/>

<br><br>

__[Next Create Linux Root File System image configuration](https://github.com/ArrowElectronics/arrow-sockit/wiki/Create-Linux-Root-File-System-image-configuration)__

__[Return to - Create u boot for the custom board](https://github.com/ArrowElectronics/arrow-sockit/wiki/create-u-boot-for-the-custom-board)__