The reader has now built a Linux distribution tailored to the custom soc board. It is useful to explore the booted Linux system and examine some peripherals in the FPGA mapped to to Cortex-A9 processor.

## Review the devicetree

The devicetree for my-custom-soc-board was built using the methodology described in this section on [Rocketboards](https://rocketboards.org/foswiki/Documentation/HOWTOCreateADeviceTree#Main_system_device_tree_integration_method). A few different approaches are discussed and this Linux build employed the [Main system device tree integration method](https://rocketboards.org/foswiki/Documentation/HOWTOCreateADeviceTree#Main_system_device_tree_integration_method).

The devicetree source is hierarchical and uses a number of files. The custom soc board devicetree uses the following source files of interest.
<br/><br/>
| __File__ | __Description__ |
| --- | --- |
| [socfpga_cyclone5_my_custom_soc_board.dts](https://github.com/arrow-socfpga/meta-my-custom-soc-board/blob/warrior-sockit/recipes-kernel/linux/config/devicetree/socfpga_cyclone5_my_custom_soc_board.dts) | custom, board specific, top level. enables selected HPS peripherals |
| [socfpga_cylone5.dtsi](https://github.com/arrow-socfpga/linux-socfpga/blob/socfpga-4.14.130-ltsi/arch/arm/boot/dts/socfpga_cyclone5.dtsi) | generic SoC setup | 
| [my_custom_soc_board_fpga.dtsi](https://github.com/arrow-socfpga/meta-my-custom-soc-board/blob/warrior-sockit/recipes-kernel/linux/config/devicetree/my_custom_soc_board_fpga.dtsi) | defines all custom FPGA peripherals|
| [socfpga.dtsi](https://github.com/arrow-socfpga/linux-socfpga/blob/socfpga-4.14.130-ltsi/arch/arm/boot/dts/socfpga.dtsi) | defines all HPS peripherals | 








__[Return to - Review the Linux Kernel recipe](review-the-linux-kernel-recipe)__

__[Return to - Building Linux for Custom SoC FPGA Systems Using the Yocto Project](Building-Linux-for-Custom-SoC-FPGA-Systems-Using-the-Yocto-Project#table-of-contents)__