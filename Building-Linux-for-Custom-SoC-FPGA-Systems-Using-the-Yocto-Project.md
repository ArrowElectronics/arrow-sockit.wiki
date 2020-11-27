# Building Linux for Custom SoC FPGA Systems Using the Yocto Project

# Overview
Welcome to the Arrow Electronics Linux wiki site. These pages are dedicated to instructing the reader on how to publish a Linux build system for their custom Intel&reg; SoC FPGA based design using the Yocto Project. The Yocto Project is well suited to providing a deterministic, repeatable build system. 

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/yp-how-it-works-new-diagram.png" width="500" />

# Table of Contents
1. [Workshop Presentation]
2. [Introduction to Yocto](#introduction-to-yocto) 
3. [Prerequisites](#prerequisites)
4. [Getting started](#getting-started)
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

### Recommended References and Reading

The [yocto Project organization](https://www.yoctoproject.org/) provides a rich set of resources for developers. Areas that we recommend include

* [Getting Started: The Yocto Project Overview](https://www.yoctoproject.org/software-overview/)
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

Once this particular image is built, you can start QEMU, which is a Quick EMUlator that ships with the Yocto Project.

       $ runqemu qemux86

# Final Setup

	c. add the meta-myboard layer to build/conf/bblayers.conf
	d. set MACHINE to myboard in build/conf/local.conf
	e. set default kernel version in build/conf/local.conf
	f. enable systemd services in build/conf/local.conf
