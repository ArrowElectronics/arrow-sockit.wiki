## Virtual Machine
A Virtual Machine (_VM_) running a Linux OS, is required when building the Workshops. The VM needs to run inside of a player like _VMware_&reg;.

## Micro SD Card

A Micro SD Card with at least 8GB of capacity is required.

## USB to Micro SD Card Adapter

A USB to Micro SD card adapter is required. [One like this](https://www.amazon.com/Anker-Portable-Reader-RS-MMC-Micro/dp/B006T9B6R2/ref=sr_1_4?crid=23EE0ALWFOPI3&dchild=1&keywords=usb+to+micro+sd+card+reader+adapter&qid=1608830596&sprefix=usb++to+micro+sd+card+reader%2Caps%2C177&sr=8-4) can be used.


## Install the VM and software  

A core i5 or i7 machine running Windows is required with at least 100 Gbytes of free disk space. The VM includes the Quartus and SoC EDS development tools. Yocto requires significant hard drive space to build its respective images.

### Getting the Workshop Virtual Machine (VM)
1. Download a [VMware Workstation Player&reg;](https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html) and install it.
1. Download the Arrow [Ubuntu-64bit](https://s3.amazonaws.com/arrow_sjk/socfpga_workshop/Ubuntu+64-bit.7z) VM and unzip it.
1. Open the VMware Workstation Player.
    1. Click on the \"*Open a Virtual Machine*\"
    1. Navigate to the unzipped \"*Ubuntu 64-bit.vmx*\" file and double-click it.
    1. Select "Yes" when the message __Cannot connect the virtual device sata0:1 because no corresponding device is available on the host.
Do you want to try to connect this virtual device every time you power on the virtual machine?__ is displayed
1. Click \"*Play virtual machine*\". You will be asked about copying or moving it, select \"*I Copied it*\". You should see the Ubuntu 64-bit VM in the image below:
1. The password for the VM is _**soceds1**_

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Ubuntu.png" width="700" hspace="40"/> 



<br><br>  

## Clone the Workshop source code

* Open a shell in the VM player (Ctrl + Alt + T)

* Clone the workshop source code

        $ cd ~

        $ git clone -b sockit_warrior_20.1 https://github.com/arrow-socfpga/socfpga-workshop.git

        $ cd socfpga-workshop




__[Return to Home](Home)__  