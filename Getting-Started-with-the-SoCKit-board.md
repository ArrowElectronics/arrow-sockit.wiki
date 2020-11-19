## Overview

The **Intel PSG SoC** combines a **Hard Processing System (HPS)** and an FPGA on a single device.  The HPS has dual core **ARM Cortex-A9** **Microprocessor Unit** (**MPU**) and a host of peripherals such as DDR3 controllers, Ethernet MACs, SPI controllers, and many more.  

The FPGA portion of the device is tightly coupled through high performance bridges to the HPS.  The designer can add peripherals they create or third-party IP to the FPGA and map it into the HPS.  Thus, you have a flexible and very powerful solution.

The HPS is configured using **Platform Designer**, Intel PSG's SoC/FPGA IP integration tool. Configuration includes selecting DDR memory, determining clock frequencies, and selecting which HPS peripherals your design will use. 

Platform Designer is also used to define the HPS peripheral pin outs; **Quartus** is used to define the FPGA peripheral pin outs. These two Intel PSG FPGA development tools generate the files needed for the transfer of design information from the hardware to the software domain.  

A portion of the hardware modules will create a set of handoff files that are required to build a **preloader**, a system register set (including FPGA registers), and the files required to create a **Device Tree** that will support any operating system. 

For instance, the **.socpinfo** file will be used by the software designer to create a Device Tree which will in turn be utilized to provide an interface for the device drivers in Linux or other operating system.

### Platform Designer creates the files required for Hardware to Software domain transfer:
******************* _This sections needs to be updated, new diagram_ *************************  
The diagram below shows three main areas of transfer from the hardware to software domains.
  1. The files necessary to create a custom preloader
  2. The .svd file that describes the FPGA peripherals and is used by the DS-5 register function
  3. The sopcinfo file that describes all of the HPS devices selected in Platform Designer and also those custom peripherals added in the FPGA. These are used to build a device tree. The device tree is used by the Linux kernel to determine which device drivers to load at boot time.

<br>  

## Getting Started  

### Quartus Prime tools 
The user must download and install the Intel&reg; Quartus&reg; Prime Software; either the Standard or Lite versions will work. This workshop was done with Quartus Lite Edition version 20.1.  

This link is to a video called [Introduction to Using the Intel® Quartus® Prime Software](https://www.youtube.com/watch?v=Ah6XQUHTumo) (uses the Standard Edition but it applies to the Lite as well).   


This is the link to [Download Quartus Prime 20.1 Lite Edition](https://fpgasoftware.intel.com/?edition=lite).
Verify that the **Lite Edition** and **20.1** are selected, then follow instructions to download and install.  
  

### Acquire the SocKit  
If you don't already have a SocKit it can be purchased from Arrow here: [Arrow's SocKit](https://www.arrow.com/en/products/sockit/arrow-development-tools)  

### Install WSL 1  
Windows Subsystem for Linux (WSL) is required to run various Quartus tools. Intel has put together instructions for doing this. Refer to the following link:  
[How to install the Windows* Subsystem for Linux* (WSL) on Windows* OS?](https://www.intel.com/content/www/us/en/programmable/support/support-resources/knowledge-base/tools/2019/how-do-i-install-the-windows--subsystem-for-linux---wsl--on-wind.html?wapkw=wsl)  
            
### Get the Cyclone V SoCKit ready for the Labs  
Connect cables to the connectors shown in the diagram below. All cables are provided in your SoCKit.

   <img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/Sockit.jpg" width="700"/>   

  - Connect the micro or mini (Rev E) USB cable to the USB host connector on your laptop and to the USB Blaster II connector on the SoCKit.
  - Connect the Power Supply to the Power connector on the SoCKit.  Do not power on the board at this time.

There are a few jumpers that require configuring before proceeding with the labs.
  - BOOTSEL[2..0] jumpers.  These should be configured as "100" to select boot from SD card 3.3V   
  - CLKSEL[1..0] jumpers.  These should be configured as "00" for the slowest HPS peripheral clock speed option.  

Ensure that the jumpers are configured as indicated below.  
   <img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/KitJumpers.jpg" width="400"/>   

Modify the default MSEL bit settings.  The board needs to be set to configure in the FPPx32, fast, compressed mode. This will allow u-boot to configure the FPGA.  

  - SW6 is located on the bottom side of the SoCKit. 
  - Please change MSEL[0:4] to 01010.
   <img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/Switch6.jpg" width="200"/>   

Verify that the JTAG chain is correctly configured. The JTAG chain switch is located to the right of the green audio connector. 
  - HSMC_EN should be disabled (left position) and the HPS_EN should be enabled (right position).  
   <img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/SW4.jpg" width="500"/>   

### Verify the USB Blaster II Device Driver is Installed  

  - Turn your SoCKit on by pressing the red power button next to the power connector. 
  - Open a NIOS II 20.1 Command Shell  
Select the Windows Start button then go to: Intel PSG 20.1.0.711 Lite Edition -> NIOS II Command Shell  
  - Type jtagconfig at the prompt and press enter.  
  - If the jtagconfig command fails (“No JTAG hardware available”message), then the driver is not installed.  
  - Follow the steps in this document to install the driver [USB BlasterInstall](https://github.com/ArrowElectronics/arrow-sockit/blob/master/USB_BlasterInstall.jpg). Go to section **3.1. Installing the Intel FPGA Download Cable Driver on Windows**.  

***


<br>  

**[Next: _Golden Hardware Reference Design (GHRD)_](https://github.com/ArrowElectronics/arrow-sockit/wiki/Golden-Hardware-Reference-Design-(GHRD))**  
**[Back to: _Custom SoC FPGA Workshop_](https://github.com/ArrowElectronics/arrow-sockit/wiki/Custom-SoC-FPGA-Workshop)**
