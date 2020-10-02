# OVERVIEW
The Intel PSG SoC combines a Hard Processing System (HPS) and an FPGA on a single device.  The HPS has dual core ARM Cortex-A9 MPUs and a host of peripherals such as DDR3 controllers, Ethernet MACs, SPI controllers and many more.  The FPGA portion of the device is tightly coupled through high performance bridges to the HPS.  The designer can add peripherals they create or third party IP to the FPGA and map it into the HPS.  Thus you have a flexible and very powerful solution.

**This hardware lab provides an answer to following questions that a hardware developer might have:**
How do I build a complete customized HPS SoC system?

How do I create an HPS in Platform Designer to realize a custom ARM SoC system with bridges to the FPGA?
	
How do I configure the HPS in Platform Designer to realize a unique set of HPS peripherals for a custom SoC system?
	
How do I use standard Platform Designer components to create a customized set of FPGA peripherals for my SoC system?

How do I use System Console to verify the peripherals in my SoC system are working properly?

How do I use ModelSim to simulate and therefore validate the peripherals in my SoC system? 
 
The HPS is configured using Platform Designer, Intel PSG's SoC/FPGA IP integration tool. Configuration includes selecting DDR memory, determining clock frequencies and selecting which HPS peripherals your design will use. As such Platform Designer inherently has most of the information to satisfy the questions asked above.  Platform Designer is also used to define the HPS peripheral pin outs and Quartus is used to define the FPGA peripheral pin outs.
These two Intel PSG FPGA development tools will generate the files needed for the transfer of design information from the hardware to the software domain.  A portion of the hardware modules will create a set of handoff files that are required to build a preloader, a system register set (including FPGA registers) and the files required to create a Device Tree that will support any operating system. For instance, the .socpinfo file will be used by the software designer to create a Device Tree which will in turn be utilized to provide an interface for the device drivers in Linux or other operating system.

## Agenda

### 1. [Introduction and Workshop Objectives](#introduction-and-workshop-objectives)  
### 2. [System Architecture Overview](#System-Architecture-Overview)  
### 3. [System Design Overview](#System-Design-Overview)  
### 4. [System Tool Flow \[LAB\]](#system-tool-flow-LAB)   
### 5. [Cyclone V SoCKit Overview](#cyclone-V-sockit-overview)  
### 6. [Hardware Debug \[LAB\]](#hardware-debug-lab)  
### 7. [Next Steps](#next-steps)  


## 1. Introduction and Workshop Objectives  
### 1.1 First Things First:   
What Is An FPGA?  
**FPGA** stands for Field Programmable Gate Array
* Field programmable
  * Program (and re-program) product features and functions.
  * Reconfigure hardware for specific applications even after the device is deployed in the field.
* Gate Array – a configurable array of basic building blocks within a specific device
  * Logic Elements
  * DSP Blocks
  * Memory
  * PLLs and clocking resources

* Why use FPGAs?
  * Flexible
  * Customizable
  * Low development cost (no expensive ASIC development tools)
  * Fast time to market (quickly make modifications to an existing design)

* Why do engineers love FPGAs?
  * Digital Etch-a-Sketch (no more mistakes, just re-program and start over).
  * Easy for anybody to get started with free tools and inexpensive dev kits.

Intel PSG Device Series Overview



## 2. System Architecture Overview  
## 3. System Design Overview  
## 4. System Tool Flow LAB   
## 5. Cyclone V SoCKit Overview  
## 6. Hardware Debug LAB  
## 7. Next Steps  

