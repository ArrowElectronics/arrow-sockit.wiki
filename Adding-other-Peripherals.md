Peripherals in the GHRD are added in this section and the finishing touches are done to the [Platform Designer](https://www.youtube.com/watch?v=6srZw3kGXA8&list=PL0pU5hg9yniZ2ka-XBXROXNR0pAEAEFCB&index=12) build.

The peripherals that will be added:  
[Avalon MM Pipeline Bridge](#add-avalon-mm-pipeline-bridge)\
[Push Button IP](#add-push-button-ip)\
[DIP Switch IP](#add-dip-switch-ip)\
[LED IP](#add-led-ip)\
[Onchip Memory](#add-onchip-memory)\
[JTAG UART](#add-jtag_uart)\
[Interrupt Latency Counter](#add-interrupt-latency-counter)\
[System ID](#add-the-System-id-peripheral)\
[JTAG to Avalon Master Bridges](#add-jtag-to-avalon-master-bridges)\
[Interrupt Capture Module](#add-interrupt-capture-module)\
[In-System Sources and Probes](#add-in-system-sources-and-probes)\
[Assign Base Addresses and Interrupt Numbers](#assign-base-addresses-and-interrupt-numbers)

All of the peripherals will be added before any connections are made. Because they are not connected, errors in red will appear in the _Messages_ window. Ignore these for now, they will all go away after the connections, addresses, and interrupts are assigned at the end of this section.


## Add Avalon MM Pipeline Bridge
- Type "pipeline" in the IP Catalog search bar to filter the component library
- In the _IP Catalog_ under _Basic Functions > Bridges and Adaptors > Memory Mapped_ find the **Avaon-MM Pipeline Bridge** 
- Double-click it to add it to the **System Contents**
- The dialog box for the component settings will be displayed
- Check the box for _Use automatically-determined address width_
- Leave the rest of the setting at their default
<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/MM_Bridge.png" width="400" />  

- Click **Finish**
- Leave the default name **mm_bridge_0**  


## Add Push Button IP
-Find the **PIO (Parallel I/O) Intel FPGA IP** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- Set the Width to **4** and the Direction to **Input**
- In the **Edge capture register** section check the **Synchronously capture** box and set the Edge Type to **FALLING**
- Check the **Generate IRQ** box and set the IRQ Type to **EDGE**
<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/ButtonPIO.png" width="400" />  

- Click **Finish**  
- Rename it **button_pio**   
- Double-Click in the Export column of **external_connections** and press the **enter** key to accept the default export name.


## Add DIP Switch IP
- Type "pio" in the IP Catalog search bar to filter the component library.
- In the _IP Catalog_ under _Processors and Peripherals > Peripherals_ find the **PIO (Parallel I/O) Intel FPGA IP**  
- Double-click it to add it to the **System Contents**. 
- Set the Width to `4` and the Direction to `Input`
- Check both boxes in the **Edge capture register** section and set the **Edge Typ:** to **ANY**
- Check the **Generate IRQ** box and set the **IRQ Type:** to **EDGE**
<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/DipSwPIO.png" width="400" />  

- Click **Finish**.
- Rename it **dipsw_pio**. 
- Double-Click in the Export column of **external_connections** and press the **enter** key to accept the default export name.


## Add LED IP
-Find the **PIO (Parallel I/O) Intel FPGA IP** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- Set the Width to `4` and the Direction to **Output**
<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/LED_PIO.png" width="400" />  

- Click **Finish**
- Rename it **led_pio**
- Double-Click in the Export column of **external_connections** and press the **enter** key to accept the default export name.


## Add Onchip Memory
- Type "onchip" in the IP Catalog search bar to filter the component library.
- In the _IP Catalog_ under _Basic Functions > On Chip Memory_ find the **On Chip Memory (RAM or ROM) Intel FPGA IP**  
- Double-click it to add it to the **System Contents**  
- Set the _S1 Data width_ to **64** and the _Total memory size_ to **65536** _bytes_  
- Leave the rest of the setting at their default  
- Click **Finish**  
<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/OnChipMem.png" width="400" />  

- Leave the default name **onchip_memory2_0**  


## Add JTAG UART
- Type "jtag_uart" in the IP Catalog search bar to filter the component library.
- In the _IP Catalog_ under _Interface Protocols > Serial_ find the **JTAG UART Intel FPGA IP**  
- Double-click it to add it to the **System Contents**  
- Leave the default settings
<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/JtagUart.png" width="400" />  

- Click **Finish**  
- Rename it **jtag_uart**  


## Add Interrupt Latency Counter
- Type "interrupt" in the IP Catalog search bar to filter the component library
- In the _IP Catalog_ under _Processors and Peripherals > Inter-Process Communication_ find the **Interrupt Latency Counter Intel FPGA IP** 
- Double-click it to add it to the **System Contents**
- Change the _IRQ_PORT_COUNT_ to 3
- Leave the rest of the setting at their default
- Click **Finish**
<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/InterruptCapture.png" width="400" />  

- Rename it **ILC**


## Add the System ID Peripheral
- Type "system id" in the [IP Catalog](https://www.intel.com/content/www/us/en/programmable/quartushelp/18.1/index.htm#hdl/mega/mega_view_megawiz.htm) search bar to filter the component library.
- In the _IP Catalog_ under _Basic Functions > Simulation; Debug and Verfication > Debug and Performance_ find the **System ID Peripheral Intel FPGA IP**  
- Double-click it to add it to the **System Contents**. 
- In the wizard, make the following settings and change the **32 bit System ID** parameter to `0x000015d0`
- Click **Finish**.
<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/SysID.png" width="400" />  

- Highlight the System ID peripheral and either hit F2 or right-click and select _Rename_. Rename the peripheral to **sysid_qsys**.  


## Add JTAG to Avalon Master Bridges
- Type "jtag" in the IP Catalog search bar to filter the component library.
- In the _IP Catalog_ under _Basic Functions > Bridges and Adaptors > Memory Mapped_ find the **JTAG to Avalon Master Bridge**  
- Double-click it to add it to the **System Contents**. 
- Click **Finish**
- Repeat this two more time to create a total of three JTAG to Avalon Master Bridges
<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/JtagAvaMasterBrg.png" width="400" />  

- Rename them as follows: **fpga_only_master**, **f2sdram_only_master**, and **hps_only_master**


## Add Interrupt Capture Module
- In the _IP Catalog_ under _Other_ find the **Interrupt Capture Module** 
- Double-click it to add it to the **System Contents**
- Leave the settings at their default
- Click **Finish**
<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/InterruptCapture.png" width="400" />  

- Leave the default name **intr_capturer_0**  


## Add In-System Sources and Probes
- Type "probes" in the IP Catalog search bar to filter the component library
- In the _IP Catalog_ under _Basic Functions > Simulation; Debug and Verification > Debug and Performance > Intel FPGA In-System Sources & Probes_ find the **Intel FPGA In-System Sources & Probes** 
- Double-click it to add it to the **System Contents**
- Change the _The 'Instance ID' of this instance (optional)_ to **RST**
- Change the _Probe Port Width[0..512]_ to **0**
- Change the _Source Port Width[0..512]_ to **3**
- Check the box for _Use Source Clock_
- Leave the rest of the setting at their default
- Click **Finish**
<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/InSysSourceProbes.png" width="400" />  

- Leave the default name **in_system_sources_probes_0**  
- Double-Click in the Export column of **external_connections**, type "issp_hps_resets", then press the **enter** 

## Make System Connections 
- At this point all the peripherals have been added to the system. The next step is to connect the clock, reset, master, and slave buses 
- Use the diagram below to make these system connections
- There are two methods for establishing a connection:
  1. By clicking the small circle that intersects the horizontal and vertical bus lines.
  2. Right-clicking the component, select _Connections_, and then select the bus(es) desired.
- As an example, for the **sysid_qsys** peripheral:
   - Connect the **clk** port to **clk_0/clk** spine
   - Connect the **reset** port to the **clk_0/clk_reset** spine.  
   - Connect the **control_slave** bus to both the fpga_only_master.master and mm_bridge_0.m0 buses.  
<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/SysIdConnections.png" width="600" /> 

<br>

- There are many connections, and for an orderly process of going about this it is recommended that the user start with the left-most vertical spine (clk_0.clk), go down making all connections, then go to the next vertical spine. 
Note that there are several master buses that have no connections: hps_0.hsf_reset, hps_0.hsf_axi_master, and hps_0.f2h_irq1.

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/SystemConnections.png" width="700" /> 

## Assign Base Addresses and Interrupt Numbers

Normally, IP base addresses are assigned by performing this step: 
   From the [Platform Designer](https://www.youtube.com/watch?v=6srZw3kGXA8&list=PL0pU5hg9yniZ2ka-XBXROXNR0pAEAEFCB&index=12) menu bar, select `System -> Assign Base Addresses`.  
**BUT** in this case, we need to assign the base addresses manually and lock them because the Linux device tree is expecting them to be assigned at specific addresses. To do this double-click the address in the **Base** column and modify it, then click the **open lock** icon to the left of it to **lock** the address.  


  
Make the following assignments  
  
| Port | Base Address | Interrupt (if applicable) |
|------|--------------|-----------|
| mm_bridge_0 | 0x0000_0000 | N/A |   
| button_pio | 0x0001_00c0 | IRQ #1 |    
| dipsw_pio | 0x0001_0080 | IRQ #0 |
| led_pio | 0x0001_0040 | N/A |
| onchip_memory2_0| 0x0000_0000 | N/A |
| jtag_uart | 0x0002_0000 | IRQ #2 |
| ILC | 0x0004_0000 | N/A |
| sysid_qsys | 0x0001_0000 | N/A |
| intr_capturer_0 | 0x0003_0000 | N/A |    
  
<br>  

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/AddressesIrq.png" width="850" /> 

## Specify Interconnect Requirements

There are a few directives that Platform Designer requires in order to generate the design.
- Click on the **Interconnect Requirements** tab
- Change the **Limit interconnect pipeline stages to** from 1 to **3**
- Change the **last requirement** to reflect that shown in the image below. This will allow the **hps_only_master** secure access to the hps memory map
 


<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/InterconnectRequirements.png" width="1000" /> 

## Conclude settings in Platform Designer

If there are no messages in red color (or error messages), do the following:
- Click the **Generate HDL** button in the bottom right of the window 
- Click **Generate** in the **Generation window** that pops up
- Click **Close** in the **Save System** window
- Click **Close** when the **Generate** window finishes
- Optionally, close the [Platform Designer](https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-platform-designer_18_1.pdf) by clicking **Finish**  

If there are error messages in red then you very likely made a mistake or missed something. Read the message to understand the location and nature of the problem to help figure how to fix.  

<br>  

***  
<br>  
<br>  

**[ Next - Creating Top-Level Design](https://github.com/ArrowElectronics/arrow-sockit/wiki/Creating-top-level-design)**  
**[Back to Creating Processor System](https://github.com/ArrowElectronics/arrow-sockit/wiki/Creating-Processor-System)**  
**[Back to GHRD top](https://github.com/ArrowElectronics/arrow-sockit/wiki/Golden-Hardware-Reference-Design-(GHRD))**  