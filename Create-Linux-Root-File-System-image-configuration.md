For reference, [this is a an article describing custom yocto images.](https://hub.mender.io/t/how-to-create-custom-images-using-yocto-project/902)

Yocto provides a number of reference images. [Custom images](https://www.yoctoproject.org/docs/2.7.4/dev-manual/dev-manual.html#usingpoky-extend-customimage-custombb) can be derived from them. __inherit core-image__ and __IMAGE_INSTALL__ are a way to do this.

Open the recipe socfpga_yocto_workshop/meta-my-custom-soc-board/recipes-images/yocto/[core-image.bb](https://github.com/arrow-socfpga/socfpga-workshop/blob/sockit_warrior_20.1/socfpga_yocto_workshop/meta-my-custom-soc-board/recipes-images/yocto/console-image-minimal.bb) in the default editor, gedit. This recipe creates an image with the minimal set of packages required to boot the system. 

The console-image-minimal image recipe adds the previously explored custom __u-boot and rbf__ recipes to core-image . This can be seen on lines 6 and 7. 

The __gcc cross compiler tools__ could be added to the image by simply adding the line item __gcc__ to the IMAGE_INSTALL variable.

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/core-image.png" width="800" /><br><br>

A more complete [console-image.bb](https://github.com/arrow-socfpga/socfpga-workshop/blob/sockit_warrior_20.1/socfpga_yocto_workshop/meta-my-custom-soc-board/recipes-images/yocto/console-image.bb) recipe is also available. When built it will provide many more system resources in the image.


<br><br>

__[Next - Build the Custom image](build-the-custom-image)__

__[Return to - Review the Linux Kernel recipe](review-the-linux-kernel-recipe)__