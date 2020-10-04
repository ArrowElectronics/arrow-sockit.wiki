## Table of Contents
- [Overview](#Overview)  
- [Getting Started](#Getting-Started)
- [Lab 1: Examining Architecture of GHRD](Lab-1-Examining-Architecture-of-GHRD)
- [Lab 2: Create Quartus Project](Lab-2-Create-Quartus-Project)
- [Lab 3: Platform Designer](#Lab-3-Platform-Designer)
- [Lab 4: Pin Assignments](#Lab-4-Pin-Assignments)
- [Lab 5: Validate With System Console](#Lab-5-Validate-With-System-Console)

### Hardware Module Summary
The Hardware labs are based on completing the Golden Hardware Reference Design (GHRD) that is provided with the SoCKit. This is a summary of the modules:
  - Module 1: Items needed to get started
  - Module 2: Examines the architecture of the GHRD
  - Module 3: Use Quartus Prime to create a Quartus Prime project
  - Module 4: 
    - Utilize Platform Designer to build your HPS based SoC system complete with a set of HPS peripherals to interface to the peripherals on the SoCKit. 
    - Create a custom set of FPGA peripherals to interface to the HPS that also interface to peripherals on the SoCKit.
  - Module 5: Complete the Quartus Prime project by including pin assignments and timing constraints for the HPS and FPGA peripherals that were instantiated in Platform Designer.
  - Module 6: Validate the peripherals created in the FPGA using system console.

## Overview

The Intel PSG SoC combines a Hard Processing System (HPS) and an FPGA on a single device.  The HPS has dual core ARM Cortex-A9 MPUs and a host of peripherals such as DDR3 controllers, Ethernet MACs, SPI controllers and many more.  

The FPGA portion of the device is tightly coupled through high performance bridges to the HPS.  The designer can add peripherals they create or third-party IP to the FPGA and map it into the HPS.  Thus, you have a flexible and very powerful solution.

**This hardware lab provides answers to the following questions that a hardware developer might have:**
   - How do I build a complete customized HPS SoC system?
   - How do I create an HPS in Platform Designer to realize a custom ARM SoC system with bridges to the FPGA?
   - How do I configure the HPS in Platform Designer to realize a unique set of HPS peripherals for a custom SoC system?
   - How do I use standard Platform Designer components to create a customized set of FPGA peripherals for my SoC system?
   - How do I use System Console to verify the peripherals in my SoC system are working properly?
 
The HPS is configured using Platform Designer, Intel PSG's SoC/FPGA IP integration tool. Configuration includes selecting DDR memory, determining clock frequencies and selecting which HPS peripherals your design will use. As such Platform Designer inherently has most of the information to satisfy the questions asked above. 

Platform Designer is also used to define the HPS peripheral pin outs; Quartus is used to define the FPGA peripheral pin outs. These two Intel PSG FPGA development tools generate the files needed for the transfer of design information from the hardware to the software domain.  

A portion of the hardware modules will create a set of handoff files that are required to build a preloader, a system register set (including FPGA registers), and the files required to create a Device Tree that will support any operating system. 

For instance, the .socpinfo file will be used by the software designer to create a Device Tree which will in turn be utilized to provide an interface for the device drivers in Linux or other operating system.

### Platform Designer creates the files required for Hardware to Software domain transfer:
The diagram below shows three main areas of transfer from the hardware to software domains.
  1. The files necessary to create a custom preloader
  2. The .svd file that describes the FPGA peripherals and is used by the DS-5 register function
  3. The sopcinfo file that describes all of the HPS devices selected in Platform Designer and also those custom peripherals added in the FPGA. These are used to build a device tree. The device tree is used by the Linux kernel to determine which device drivers to load at boot time.

## Getting Started  
- Acquire the SocKit:  
If you don't already have a SocKit it can be purchased from Arrow here: [Arrow's SocKit](https://www.arrow.com/en/products/sockit/arrow-development-tools)  
- This lab uses Quartus Lite version 19.1.   
If it is not already installed on your computer go to this link to download. Note that there is no cost for this version. [Quartus Lite 19.1](https://fpgasoftware.intel.com/19.1/?edition=lite&platform=windows)  
- Install SoCKit Lab Files:   
  - Create the folder C:\Intel PSG_trn on your PC
  - Download the lab files by following this link and selecting the Download button: [SoCKIT_Materials_19.1.zip](https://github.com/ArrowElectronics/arrow-sockit/blob/master/SoCKIT_Materials_16.0.zip)
  - Save to C:\Intel PSG_trn on your PC
  - Extract the SoCKIT_Materials_19.1.zip file to the default folder shown below.
  - The C:\Intel PSG_trn directory should now look like this:  
   <img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/SockitInstallDir16.0.png" width="500"/>   
1.4	Get the Cyclone V SoCKit ready for the Labs 
