## Virtual Machine
A Virtual Machine (_VM_) running a Linux OS, is required when building the Workshops. The VM needs to run inside of a player like _VMware_&reg;.

# Prerequisites

The workshops require a core i5 or i7 machine with at least 100 Gbytes of free disk space. The VM includes the Quartus and SoC EDS development tools. Yocto requires significant hard drive space to build its respective images.

### Getting the Workshop Virtual Machine (VM)
1. Download a [VMware Workstation Player&reg;](https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html) and install it.
1. Download the Arrow [Ubuntu-64bit](https://s3.amazonaws.com/arrow_sjk/socfpga_workshop/Ubuntu+64-bit.7z) VM and unzip it.
1. Open the VMware Workstation Player.
    1. Click on the \"*Open a Virtual Machine*\"
    2. Navigate to the unzipped \"*Ubuntu 64-bit.vmx*\" file and double-click it.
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