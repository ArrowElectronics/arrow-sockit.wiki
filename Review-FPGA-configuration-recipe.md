This recipe's function is to move the FPGA Configuration RBF file from the custom meta layer to a build/tmp/deploy/images/<MACHINE> folder. It will then be combined into the SD card image as described in the previous section

Open the recipe socfpga_yocto_workshop/poky/meta-my-custom-soc-board/recipes-bsp/rbf/[my-custom-soc-board-rbf.bb](https://github.com/arrow-socfpga/socfpga-workshop/blob/sockit_warrior_20.1/socfpga_yocto_workshop/meta-my-custom-soc-board/recipes-bsp/rbf/my-custom-soc-board-rbf.bb) in the default editor, gedit. 


<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/custom-rbf.png" width="800" /><br/><br/>
<br/>
The following line extends the bitbake search path to the meta-my-custom-soc-board/recipes-bsp/rbf/files sub directory.

[FILESEXTRAPATHS_prepend](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-FILESEXTRAPATHS) := "${[THISDIR](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-THISDIR)}/files:"

The SRC_URI variable indicates that the RBF file is located in the files sub-directory

[SRC_URI](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-SRC_URI) =   &nbsp;&nbsp;&nbsp;&nbsp;" \\<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;file://soc_system.rbf \\<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"<br/>

The following lines of code create an intermediary images/MACHINE directory and install the RBF file there. The file is then copied to the build/tmp/deploy/images/<MACHINE> folder. 

install -d ${D}/images/${MACHINE}/<br/>
install -m 0777 ${[WORKDIR](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-WORKDIR)}/soc_system.rbf ${D}/images/${MACHINE}/<br/>
cp ${WORKDIR}/soc_system.rbf ${[DEPLOY_DIR](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#var-DEPLOY_DIR)}/images/${MACHINE}/<br/>

The RBF file was [created previously](https://github.com/ArrowElectronics/arrow-sockit/wiki/Creating-top-level-design#convert-the-fpga-image-file-to-the-raw-binary-format-rbf) by the reader.

Copy the FPGA configuration file to the custom layer

        $ cp ~/socfpga-workshop/socfpga_hw_workshop/sockit_ghrd/output_files/soc_system.rbf ~/socfpga-workshop/socfpga_yocto_workshop/poky/meta-my-custom-soc-board/recipes-bsp/rbf/files

<br>

__[Next - Create u-boot for the custom board](create-u-boot-for-the-custom-board)__

__[Return to - Review custom MACHINE configuration](review-custom-machine-configuration)__