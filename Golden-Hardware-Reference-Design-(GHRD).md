## Golden Hardware Reference Design
  
The [Golden Hardware Reference Design (GHRD)](https://rocketboards.org/foswiki/Documentation/GSRDGhrd) for the DataStorm DAQ Board provides a starter reference design. It includes a _[Platform Designer](https://www.youtube.com/watch?v=6srZw3kGXA8&list=PL0pU5hg9yniZ2ka-XBXROXNR0pAEAEFCB&index=12)_ reference design that maps a number of HDL based [FPGA](
https://www.intel.com/content/www/us/en/products/programmable/fpga/new-to-fpgas/resource-center/overview.html) peripherals to the HPS (Hard Processor System) and the _[ARM Cortex-A9](https://developer.arm.com/ip-products/processors/cortex-a/cortex-a9)_ processors. This design is intended as a starting point for new designs.  

## Overview
The Golden Hardware Reference Design is an important part of the GSRD and consists of the following components:

   - ARM Cortex&reg;-A9 MPCore HPS
   - HDMI Video output
   - One user push-button inputs
   - Two user DIP switch inputs
   - Two user I/O for LED outputs
   - JTAG UART
   - System ID
  
<details>
  <summary><b>Resources</b></summary> 
  <ul> 
    <li>Quartus Info</li>
      <ul>
          <li><a href="https://www.youtube.com/watch?v=f2UQjNAfcOY">Quartus Intro video</a></li>  
          <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-platform-designer_18_1.pdf">Platform Designer</a></li>
          <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-scripting.pdf">Scripting</a></li>
          <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-design-constraints_18_1.pdf">Design Constraints</a></li>
          <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-compiler.pdf">Design Compilation</a></li>
          <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-design-optimization_18_1.pdf">Design Optimization</a></li>
          <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-design-recommendations.pdf">Design Recommendations</a></li>
          <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-programmer_18_1.pdf">Programming Intel FPGAs</a></li>
          <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-design-debug.pdf">Debug Tools</a></li>
       </ul>
    <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/cv_5v4_HPS_TRM.pdf">Cyclone V HPS Technical Reference Manual</a></li>  
    <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/cv_51001.pdf">Cyclone V Overview</a></li>  
    <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/cv_51002_datasheet.pdf">Cyclone V Datasheet</a></li>    
    <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/cv_5v2_handbook.pdf">Cyclone V Handbook</a></li>    
    <li><a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/cv_5v3_xcvrs.pdf">Cyclone V Transceivers</a></li>
    <li><a href="https://www.intel.com/content/www/us/en/programmable/support/training/overview.html">Intel FPGA Training Courses</li>
  </ul>  

</details>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/ghrd_bd.png" width="800" /> 

## MPU Address Maps

This section presents the address maps as seen from the MPU (A9) side.

### Lightweight HPS-to-FPGA Address Map

The memory map of system peripherals in the FPGA portion of the SoC as viewed by the MPU, which starts at the lightweight HPS-to-FPGA base address 0xFF20_0000, is listed in the following table.

| __Periheral__ | __Address Offset__ | __Size (bytes)__ | __Attribute__ |
| --- | --- | --- | --- |
| sys_id | 0x1_0000 | 8 | Unique system ID |
| button_pio | 0x1_0020 | 16 | DIP switch input |
| dipsw_pio | 0x1_0030 | 16 | Push button input |
| led_pio | 0x1_0040 | 16 | LED output display |
| axi_dmac_0 | 0x9_0000 | 2K| HDMI DMA Controller |
| axi_hdmi_tx_0 | 0xA_0000 | 64K | HDMI Transmit IP |

### Interrupt Routing

The HPS exposes 64 interrupt inputs for the FPGA logic. The following table lists the interrupts from soft IP peripherals to the HPS interrupt input interface.

| __Periheral__ | __Interrupt Number__ | __Attribute__ |
| --- | --- | --- |
| jtag_uart | f2h_irq0/1[0] | JTAG UART |
| button_pio | f2h_irq0/1[1] | 1 push button (either level) |
| dipsw_pio | f2h_irq0/1[2] | 8 DIP switch inputs (falling edge) |
| axi_dmac_0 | f2h_irq0/1[4] | Video DMA Controller |



## Table of Contents

Follow these steps to create and build the GHRD
1. [Acquiring top-level files](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-top-level-files)  
2. [Creating project framework](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-project)
3. [Creating Processor System](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-hps)
4. [Adding display IP](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-add-display)
5. [Adding other Peripherals](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-finish-qsys)
6. [Creating top-level design](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-top-level)
  
Use Quartus&reg; Prime Lite version 18.1. for the build. A full build should take between 25 to 60 minutes. 

The build will produce the following items:  

| File | Description |  
|------|-------------|
| .sof      |	SRAM Object File - FPGA programming file, resulted from compiling the FPGA hardware project   |  
| Handoff |	Folder containing a description of the hardware to be used by the Preloader Generator |    
  
<br>  
  

***
<br>  
 
**[Jump to - Adding AD40xx SPI IP](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-add-ad40xx-spi)**  
**[Jump to - Build Bootloader/ Devicetree](https://github.com/ArrowElectronics/data-storm-daq/wiki/Bootloader)**    

**[Return to DataStorm DAQ GSRD Documentation](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-System-Reference-Design-(GSRD))**  
 **[Return to Platform Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)**
