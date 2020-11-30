# Building Linux for Custom SoC FPGA Systems Using the Yocto Project

# Overview
Welcome to the Arrow Electronics Linux wiki site. These pages are dedicated to instructing the reader on how to publish a Linux build system for their custom Intel&reg; SoC FPGA based design using the Yocto Project. The Yocto Project is well suited to providing a deterministic, repeatable build system. 

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/yp-how-it-works-new-diagram.png" width="500" />

# Table of Contents
1. [Workshop Presentation]
2. [Introduction to Yocto](#introduction-to-yocto) 
3. [Prerequisites](#prerequisites)
4. [Getting started](#(https://github.com/ArrowElectronics/arrow-sockit/wiki/Getting-started)
5. [Customizing Your Build for Specific Hardware](#customizing-your-build-for-specific-hardware)
5. [Create a Custom Board Layer](#create-a-custom-board-layer)
6. [Final Setup](#final-setup)
7. [Build Yocto](#build-yocto)
8. [Navigating the Build](navigating-the-build)
9. [Debugging the Build](debugging-the-build)
10. [Useful Commands](useful-commands)
11. [Additional Learning](additional-learning)


## Introduction to Yocto

The Yocto Project is an open source collaboration project that helps developers create custom Linux-based systems for embedded products, regardless of the hardware architecture. The project provides a flexible set of tools and a space where embedded developers worldwide can share technologies, software stacks, configurations and best practices which can be used to create tailored Linux images for embedded devices.

The project provides a standard to delivering hardware support and software stacks, allowing the interchange of software configurations and builds. The tools allow users to build and support customizations for multiple hardware platforms and software stacks in a maintainable and scalable way.

Historically the project grew from, and works with the OpenEmbedded Project which is where the build system and some of the meta-data are derived.

### Workshop goals

Yocto is a broad subject that requires extensive knowledge. This workshop aims to introduce the reader to this build system and the tools that are available from the Yocto Foundation that will assist in self-learning and developing expertise. This workshop will incrementally walk the reader through increasingly complex build systems. While Yocto by definition supports multiple processor architectures, this workshop will focus on SoC FPGAs from Intel.

The workshop will target an Arrow SoCKit Development Board for convenience. These are [readily available at arrow.com](https://www.arrow.com/en/products/sockit/arrow-development-tools). The reader will initially build an x86 based yocto distribution that can be emulated on an x86 host. A custom Intel (formerly Altera) layer will be added to support Intel and third party (Including Arrow) SoC FPGA custom hardware development kits. A simple Linux system will be built that boots on the Arrow SoCKit Development kit. This will be implemented by adding the Altera BSP layer to the Yocto build system.

Finally, the reader will learn how to create a custom layer to support booting Linux on their own custom Intel SoC FPGA hardware platforms.

### Recommended References and Reading

The [yocto Project organization](https://www.yoctoproject.org/) provides a rich set of resources for developers. Areas that we recommend include

* [Getting Started: The Yocto Project Overview](https://www.yoctoproject.org/software-overview/)
* [Yocto Project Overview and Concepts Manual](https://www.yoctoproject.org/docs/2.7.4/overview-manual/overview-manual.html)
* [Yocto Project Documentation](https://docs.yoctoproject.org/2.7.4/) for the Warrior release.
* [Community Resources](https://www.yoctoproject.org/learn/) which include Technical articles, presentations and books.

# Prerequisites

A linux host is required to build with yocto. We recommend a core i5 or i7 machine with at least 50 Gbytes of free disk space. 100 Gbytes of free disk space is preferred.

The [following linux distributions](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#detailed-supported-distros) are supported by yocto. We recommend using [Ubuntu 16.04 (LTS)](https://releases.ubuntu.com/16.04/) since this project has successfully built with it.

The user must install [the following packages](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#ubuntu-packages) on the Ubuntu 16.04 LTS host.

        $ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib \
          build-essential chrpath socat cpio python python3 python3-pip python3-pexpect \
          xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev \
          xterm

# Getting Started

This section is derived from the [Yocto Project Quick Build Manual](https://www.yoctoproject.org/docs/2.7.4/brief-yoctoprojectqs/brief-yoctoprojectqs.html)

The Yocto Project combines, maintains and validates three (3) key development elements.

A set of integrated tools to make working with embedded Linux successful, including tools for automated building and testing, processes for board support and license compliance, and component information for custom Linux-based embedded operating systems
A reference embedded distribution (called Poky)
The OpenEmbedded build system, co-maintained with the OpenEmbedded Project
There are many different open source components and tools within the Yocto Project umbrella.

Poky, the reference embedded OS is actually a working BUILD EXAMPLE which will build a small embedded OS with the included build system (BitBake, the build engine and OpenEmbedded-Core, the core build system metadata).

The build system is downloaded with Poky build instruction "files" called recipes and layers (defined below). You can alter, copy, or use the Poky build specifics in any way you might need to in order to create your custom embedded Linux.


## Clone Poky

Create a working directory.

        $ mkdir my_yocto_project
        $ cd my_yocto_project

Clone the reference embedded distribution (called Poky). Checkout the warrior branch.

        $ git clone -b warrior git://git.yoctoproject.org/poky.git

## Initialize the Build Environment

From within the poky directory, run the oe-init-build-env environment setup script to define Yocto Project's build environment on your build host.

        $ cd poky
        $ source oe-init-build-env

A notification will advise the user that the [local.conf](https://www.yoctoproject.org/docs/2.7.4/ref-manual/ref-manual.html#structure-build-conf-local.conf) file has been automatically created with default settings since it was not defined by the user. There will be instructions showing how to do customize this later in the workshop.

## Build the Image

        $ bitbake core-image-minimal

The build will sometimes fail due to network stability or temporary unavailability of certain sites. If this occurs, repeat the build command and the build will continue.

This will take up to a few hours to build. Later additions to the build environment will be incremental and will not take as long.

## Simulate Your Image Using QEMU

Once this particular image is built, you can start QEMU, which is a [Quick EMUlator](https://www.yoctoproject.org/docs/2.7.4/dev-manual/dev-manual.html#dev-manual-qemu) that ships with the Yocto Project.

        $ runqemu qemux86

This will launch the emulated Linux operating system in a new shell. Use 'root' as the login.

# Customizing Your Build for Specific Hardware

So far, all you have done is quickly built an image suitable for emulation only. This section shows you how to customize your build for specific hardware by adding a hardware layer into the Yocto Project development environment.

In general, layers are repositories that contain related sets of instructions and configurations that tell the Yocto Project what to do. Isolating related metadata into functionally specific layers facilitates modular development and makes it easier to reuse the layer metadata.

Note: By convention, layer names start with the string "meta-".

## Clone the Layer 

Use Git to make a local copy of the layer on your machine. You can put the copy in the top level of the Poky repository created earlier:

     $ git clone https://github.com/kraj/meta-altera.git

The hardware layer now exists with other layers inside the Poky reference repository on your build host as meta-altera and contains all the metadata needed to support hardware from Altera, which is owned by Intel.

## Change the Configuration to Build for a Specific Machine

The MACHINE variable in the build/local.conf file specifies the machine for the build. The default MACHINE variable was set to qemu. For this example, set the MACHINE variable to "cyclone5". 

1. Open the build/local.conf file in the default editor, gedit
2. Navigate to the line MACHINE ?= "qemux86". Add a # to the beginning of the line to comment it out.
3. Insert the following on the next line. MACHINE ?= "cyclone5"

## Change the Configuration to Build for a Specific Linux Kernel

Continuing with the build/local.conf file.

1. Insert the following line to define the Linux Kernel provider. PREFERRED_PROVIDER_virtual/kernel ?= "linux-altera-ltsi
2. Insert the following line to define the Linux Kernel version. PREFERRED_VERSION_linux-altera-ltsi ?= "4.14.130%"

## Change the Configuration to set the number of Processor Threads

If your build machine has at least 8GB of DRAM then it is advisable to specify the number of threads = 8, otherwise use 4. This specifies how many build processes can be managed in parallel and can shorten build times.

Continuing with the build/local.conf file.

1. Insert the following line to define the number of build threads. BB_NUMBER_THREADS = "8"
2. Save the file

## Add Your Layer to the Layer Configuration File

Before you can use a layer during a build, you must add it to your bblayers.conf file, which is found in the Build Directory's conf directory.

Use the bitbake-layers add-layer command to add the layer to the configuration file:

     $ cd build
     $ bitbake-layers add-layer ../meta-altera
     $ cd ..

## Modify the configuration to target the Arrow SoCKit Development kit. Correct an Error in cyclone5.conf

The cyclone5 configuration file supports builds for a number of different Cyclone V SoC development kits including the Arrow SoCKit. The build defaults to the Intel Cyclone V Development kit. Modify this file to target the SoCKit.

1. Open the meta-altera/conf/machine/cyclone5.conf file in the default editor, gedit
2. Line 7 by default builds uboot for the Intel Cyclone V SoC Development kit. Modify this line to select the sockit

        UBOOT_CONFIG ??= "sockit"

3. Line 28 by default builds a Linux devicetree for the Intel Cyclone V Development kit. Modify this line to select the SoCKit.

        UBOOT_EXTLINUX_FDT_default ?= "../socfpga_cyclone5_sockit.dtb" 

4. Navigate to the line 16. There is a name mismatch for the deo nano board. Modify this to the following so the Yocto build does not error out.

        socfpga_cyclone5_deo_sockit.dtb

5. Save the file


## Rebuild

Repeat the build. This will incrementally build portions of code specific to the cyclone5 MACHINE and the Linux version selected. This build will also take a significant amount of time since it has to rebuild targetting an ARM processor and not an x86 architecture as was done previously.

        $ bitbake core-image-minimal

## Copy the Linux image to a micro SD card.

Yocto builds a complete SD card image, including formatting for binary, FAT, and Linux partitions. 

Insert a micro SD card (at least 4GB) into a USB adaptor. Determine the device associated with the SD card on the host. Run the command below before and after inserting the SD card. The new drive letter will show up as /dev/sdX/ where 'X' represents the actual letter (a,b,c,d etc).

        $cat proc/partitions

Use the dd utility to write the yocto image to the SD card. 

        $ sudo dd if=build/tmp/deploy/images/cyclone5/core-image-minimal-cyclone5<build_number>.rootfs.wic of=/dev/sdX bs=1M seek=0 && sync

Eject the mounted drive before removing the SD card media.

## Connect to the target terminal

* A wired Micro USB serial port connection between the host PC and the embedded target is required
* Plug in the SoCKit DC power supply. Press the power button.
* Launch a linux terminal (like _Tera Term VT_ or _Putty_) and connect using __serial port__
* Select __115200__ baud
* __[Select the appropriate target COM port](https://superuser.com/questions/1059447/how-to-check-com-ports-in-windows-10)__
* Plug in the SD card.
* Press the Warm Reset button to begin the boot.

This order of operation is useful if the reader wishes to see the complete boot from Power On, including the bootloader. The boot will halt at the Linux login. Use root as the username.

## Boot the Linux image on the SoCKit board.	

 

# Final Setup

	c. add the meta-myboard layer to build/conf/bblayers.conf
	d. set MACHINE to myboard in build/conf/local.conf
	e. set default kernel version in build/conf/local.conf
	f. enable systemd services in build/conf/local.conf
