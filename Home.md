# Building Linux for Custom SoC FPGA Systems Using the Yocto Project

# Overview
Welcome to the Arrow Electronics Linux wiki site. These pages are dedicated to instructing the reader on how to publish a Linux build system for their custom Intel&reg; SoC FPGA based design using the Yocto Project. The Yocto Project is well suited to providing a deterministic, repeatable build system. 

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/yp-how-it-works-new-diagram.png" width="500" />

# Table of Contents
1. [Introduction to Yocto](#introduction-to-yocto)  
2. [Initial Setup](#initial-setup)
3. [Create a Custom Board Layer](#create-a-custom-board-layer)
4. [Final Setup](#final-setup)
5. [Build Yocto](#build-yocto)
6. [Navigating the Build](navigating-the-build)
7. [Debugging the Build](debugging-the-build)
8. [Useful Commands](useful-commands)
9. [Additional Learning](additional-learning)
10. [Yocto Example Using the SoCKit GSRD](yocto-example-using-the-sockit-gsrd)

## Introduction to Yocto

The Yocto Project is an open source collaboration project that helps developers create custom Linux-based systems for embedded products, regardless of the hardware architecture. The project provides a flexible set of tools and a space where embedded developers worldwide can share technologies, software stacks, configurations and best practices which can be used to create tailored Linux images for embedded devices.

The project provides a standard to delivering hardware support and software stacks, allowing the interchange of software configurations and builds. The tools allow users to build and support customizations for multiple hardware platforms and software stacks in a maintainable and scalable way.

Historically the project grew from, and works with the OpenEmbedded Project which is where the build system and some of the meta-data are derived.

# Initial Setup

git clones etc - take from shell script

# Final Setup

	c. add the meta-myboard layer to build/conf/bblayers.conf
	d. set MACHINE to myboard in build/conf/local.conf
	e. set default kernel version in build/conf/local.conf
	f. enable systemd services in build/conf/local.conf

