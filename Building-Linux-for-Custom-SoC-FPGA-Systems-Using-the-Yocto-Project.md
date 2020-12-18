# Overview
Welcome to the Arrow Electronics Linux wiki site. These pages are dedicated to instructing the reader on how to publish a Linux build system for their custom Intel&reg; SoC FPGA based design using the Yocto Project. The Yocto Project is well suited to providing a deterministic, repeatable build system. 

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/yp-how-it-works-new-diagram.png" width="800" />

# Table of Contents
1. [Workshop Presentation]
1. [Introduction to Yocto](#introduction-to-yocto)
    1. [Workshop goals](Building-Linux-for-Custom-SoC-FPGA-Systems-Using-the-Yocto-Project#workshop-goals)
    1. [Recommended References and Reading](Building-Linux-for-Custom-SoC-FPGA-Systems-Using-the-Yocto-Project#recommended-references-and-reading) 
1. [Prerequisites](#prerequisites)
    1. [Linux host](Building-Linux-for-Custom-SoC-FPGA-Systems-Using-the-Yocto-Project#linux-host)
    1. [SoC Embedded Development Suite](Building-Linux-for-Custom-SoC-FPGA-Systems-Using-the-Yocto-Project#soc-embedded-development-suite)
1. [Getting started](getting-started)
    1. [Clone Poky](getting-started#clone-poky)
    1. [Initialize the Build Environment](getting-started#initialize-the-build-environment)
    1. [Build the Image](getting-started#build-the-image)
    1. [Simulate Your Image Using QEMU](getting-started#simulate-your-image-using-qemu)
1. [Customizing your Build for Specific Hardware](customizing-your-build-for-specific-hardware)
    1. [Clone the Layer](customizing-your-build-for-specific-hardware#clone-the-layer)
    1. [Change the Configuration to Build for a Specific Machine](customizing-your-build-for-specific-hardware#change-the-configuration-to-build-for-a-specific-machine)
    1. [Change the Configuration to Build for a Specific Linux Kernel](customizing-your-build-for-specific-hardware#change-the-configuration-to-build-for-a-specific-linux-kernel)
    1. [Change the Configuration to set the number of Processor Threads](customizing-your-build-for-specific-hardware#change-the-configuration-to-set-the-number-of-processor-threads)
    1. [Add Your Layer to the Layer Configuration File](customizing-your-build-for-specific-hardware#add-your-layer-to-the-layer-configuration-file)
    1. [Modify the configuration to target the Arrow SoCKit Development kit. Correct an Error in cyclone5.conf](customizing-your-build-for-specific-hardware#modify-the-configuration-to-target-the-arrow-sockit-development-kit-correct-an-error-in-cyclone5conf)
    1. [Rebuild](customizing-your-build-for-specific-hardware#rebuild)
    1. [Copy the Linux image to a micro SD card.](customizing-your-build-for-specific-hardware#copy-the-linux-image-to-a-micro-sd-card)
    1. [Connect to the target terminal](customizing-your-build-for-specific-hardware#connect-to-the-target-terminal)
    1. [Boot the Linux image on the SoCKit board.](customizing-your-build-for-specific-hardware#boot-the-linux-image-on-the-sockit-board)
1. [Create a Custom Board Layer](create-a-custom-board-layer)
    1. [Requirements for Booting a custom SoC FPGA board](create-a-custom-board-layer#requirements-for-booting-a-custom-soc-fpga-board)
    1. [Get the custom layer source files](create-a-custom-board-layer#get-the-custom-layer-source-files)
    1. [Review custom MACHINE configuration](review-custom-machine-configuration)
    1. [Review FPGA configuration recipe](review-fpga-configuration-recipe)
    1. [Create u-boot for the custom board](create-u-boot-for-the-custom-board)
        1. [Typical HPS Boot Flow](create-u-boot-for-the-custom-board#typical-hps-boot-flow)
        1. [HPS customization and u-boot](create-u-boot-for-the-custom-board#hps-customization-and-u-boot)
        1. [Source code file structure for u-boot](create-u-boot-for-the-custom-board#source-code-file-structure-for-u-boot)
        1. [Review custom u-boot recipe](create-u-boot-for-the-custom-board#review-custom-u-boot-recipe)
        1. [Generate u-boot Custom Board source code based on the Quartus Handoff folder](create-u-boot-for-the-custom-board#generate-u-boot-custom-board-source-code-based-on-the-quartus-handoff-folder)
    1. [Review the Linux Kernel recipe](review-the-linux-kernel-recipe)
    1. [Create Linux Root File System image configuration](Create-Linux-Root-File-System-image-configuration)
1. [Build the Custom Image](build-the-custom-image)
    1. [Change the Configuration to Build for the my-custom-soc-board MACHINE](build-the-custom-image#change-the-configuration-to-build-for-the-my-custom-soc-board-machine)
    1. [Add the meta-my-custom-soc-board Layer to the Layer Configuration File](build-the-custom-image#add-the-meta-my-custom-soc-board-layer-to-the-layer-configuration-file)
    1. [Build the custom console-image-minimal](build-the-custom-image#build-the-custom-console-image-minimal)
    1. [Copy the Linux image to a micro SD card](build-the-custom-image#copy-the-linux-image-to-a-micro-sd-card)
    1. [Boot the Linux image on the SoCKit board](Build-the-Custom-image#boot-the-linux-image-on-the-sockit-board)
    1. [Review the boot log](https://github.com/ArrowElectronics/arrow-sockit/wiki/Build-the-Custom-image#review-the-boot-log)
1. [Examine the live system](examine-the-live-system)
    1. [The Platform Designer memory map](examine-the-live-system#the-platform-designer-memory-map)
    1. [Examine the devicetree](examine-the-live-system#review-the-devicetree)
    1. [Review the devicetree](examine-the-live-system#examine-the-devicetree)
    1. [Modify the fpga_leds state](examine-the-live-system#modify-the-fpga_leds-state)
1. [Navigating the Build](navigating-the-build)
1. [Debugging the Build](debugging-the-build)
1. [Useful Commands](useful-commands)
1. [Additional Learning](additional-learning)


# Introduction to Yocto

The Yocto Project is an open source collaboration project that helps developers create custom Linux-based systems for embedded products, regardless of the hardware architecture. The project provides a flexible set of tools and a space where embedded developers worldwide can share technologies, software stacks, configurations and best practices which can be used to create tailored Linux images for embedded devices.

The project provides a standard to delivering hardware support and software stacks, allowing the interchange of software configurations and builds. The tools allow users to build and support customizations for multiple hardware platforms and software stacks in a maintainable and scalable way.

Historically the project grew from, and works with the OpenEmbedded Project which is where the build system and some of the meta-data are derived.

## Workshop goals

Yocto is a broad subject that requires extensive knowledge. This workshop aims to introduce the reader to this build system and the tools that are available from the Yocto Foundation that will assist in self-learning and developing expertise. This workshop will incrementally walk the reader through increasingly complex build systems. While Yocto by definition supports multiple processor architectures, this workshop will focus on SoC FPGAs from Intel.

The workshop will target an Arrow SoCKit Development Board for convenience. These are [readily available at arrow.com](https://www.arrow.com/en/products/sockit/arrow-development-tools). The reader will initially build an x86 based Yocto distribution that can be emulated on an x86 host. A custom Intel (formerly Altera) layer will be added to support Intel and third party (Including Arrow) SoC FPGA custom hardware development kits. A simple Linux system will be built that boots on the Arrow SoCKit Development kit. This will be implemented by adding the Altera BSP layer to the Yocto build system.

Finally, the reader will learn how to create a custom layer to support booting Linux on their own custom Intel SoC FPGA hardware platforms. Again, the SoCKit board will be used as a target for this purpose.

## Recommended References and Reading

Yocto is complex and requires a good understanding of its concepts and tools. This workshop does not attempt to fill that void. It is expected that the reader will self educate regarding the details of the Yocto Project. The [yocto Project organization](https://www.yoctoproject.org/) provides a rich set of resources for developers. Areas that we recommend include

* [Getting Started: The Yocto Project Overview](https://www.yoctoproject.org/software-overview/)
* [Yocto Project Overview and Concepts Manual](https://www.yoctoproject.org/docs/2.7.4/overview-manual/overview-manual.html)
* [Yocto Project Documentation](https://docs.yoctoproject.org/2.7.4/) for the Warrior release.
* [Community Resources](https://www.yoctoproject.org/learn/) which include Technical articles, presentations and books.

Hyper-links of key words have been provided in the pages that follow and provide a deeper explanation of their function based on the reference material listed above.

# Prerequisites

## Linux host

A linux host is required to build with yocto. We recommend a core i5 or i7 machine with at least 50 Gbytes of free disk space. 100 Gbytes of free disk space is preferred.

The [following linux distributions](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#detailed-supported-distros) are supported by yocto. We recommend using [Ubuntu 16.04 (LTS)](https://releases.ubuntu.com/16.04/) since this project has successfully built with it.

The user must install [the following packages](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#ubuntu-packages) on the Ubuntu 16.04 LTS host.

        $ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib \
          build-essential chrpath socat cpio python python3 python3-pip python3-pexpect \
          xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev \
          xterm

## SoC Embedded Development Suite

SoC EDS is required to create the custom bootloader portion of the workshop.

[Download the Standard 20.1 version of this tool](https://fpgasoftware.intel.com/soceds/20.1/?edition=standard&platform=windows&download_manager=direct) to the Linux host and follow the installation instructions. Select the Linux version of the Download.

__[Next- Getting Started](Getting-Started)__

__[Return to - Building Linux for Custom SoC FPGA Systems Using the Yocto Project](Building-Linux-for-Custom-SoC-FPGA-Systems-Using-the-Yocto-Project#table-of-contents)__
 
