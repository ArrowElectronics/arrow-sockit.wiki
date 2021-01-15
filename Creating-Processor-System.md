
## Create the Processor System using _Platform Designer_

- Open _[Platform Designer](https://www.youtube.com/watch?v=6srZw3kGXA8&list=PL0pU5hg9yniZ2ka-XBXROXNR0pAEAEFCB&index=12)_ from [_Quartus Prime_](https://www.intel.com/content/www/us/en/programmable/documentation/yoq1529444104707.html) via one of the two methods below:   

   - `Tools -> Platform Designer` menu, or 
   - Click on its icon <img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/qsys_symbol.png" width="30" valign="middle"/> 
in the tool bar.&nbsp;&nbsp;A blank project is created with a default name of **unsaved.qsys**. 
- Do a `File -> Save As …` to give it the name **sockit_ghrd.qsys**.
- When _Saving_ is done, click __Close__.

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/sockit_ghrd.png" width="800" /> 

### Add the HPS IP (Hard Processor System IP)

Either type `HPS` in the _IP Catalog_ search bar or, expand the `Processors and Peripherals -> Hard Processor Systems` and double-click **Arria V/Cyclone V Hard Processor System** to add it to the system. 

This action opens the **HPS** configuration window. Make the following changes:

### _FPGA Interfaces_ tab:  
   - **General**  
     Un-check all boxes, except check the box **Enable System Trace Macrocell hardware events**  
   - **AXI Bridges**  
     Leave set to their defaults  
   - **FPGA-to-HPS SDRAM Interface** section:  
     Change **f2h_sdram0** type to be **Avalon-MM Bidirectional** and **256-bit**  
   - **Resets**  
     Leave the first two boxes unchecked

     Check **Enable FPGA-to-HPS debug reset request**  
     Check **Enable FPGA-to-HPS warm reset request**  
     Check **Enable FPGA-to-HPS cold reset request**  
   - **DMA Peripheral Request**  
     Leave set to defaults  
   - **Interrupts**  
     Check the box to **Enable FPGA-to-HPS interrupts**
     Leave the rest unchecked

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/HPS1.png" width="800" />  

<br>  

### _Peripheral Pins_ tab 
   Set the peripheral pins as follows, leave all others at their default (unused):   

   | | | |
   | --- | --- | --- |
   | Ethernet Media Access Controller | _EMAC1 pin_ to **HPS I/O Set 0** | _EMAC1 mode_ to **RGMII** |
   | Quad SPI Flash Controller | _QSPI pin_ to **HPS I/O set 0** | _QSPI mode_ to **1 SS** |
   | SD/MMC Controller | _SDIO pin_ to **HPS I/O Set 0** | _SDIO mode_ to **4-bit Data** |
   | USB Controller | _USB1 pin_ to **HPS I/O Set 0** | _USB1 PHY interface mode_ to **SDR with PHY clock output mode** |
   | SPI Controller | _SPIM0 pin_ to **HPS I/O set 0** | _SPIM0 mode_ to **Single Slave Select** |
   | SPI Controller | _SPIM1 pin_ to **HPS I/O set 0** | _SPIM1 mode_ to **Single Slave Select** |
   | UART Controller | _UART0 pin_ to **HPS I/O set 0** | _UART0 mode_ to **No Flow Control** |
   | I2C Controller | _I2C1 pin_ to **HPS I/O Set 0** | _I2C1 mode_ to **I2C** |

<br>  
<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/PeripheralPins.png" width="700" />  
<br><br>   

### _Peripheral Pins Mux Table_  
- Scroll the table to the right until the GPIO column is visible and click the following pins:
  - GPIO00  
  - GPIO09  
  - GPIO35  
  - GPIO48  
  - GPIO53-56  
  - GPIO61  
  - GPIO62  


<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/PeripheralMuxTable.png" width="1000" />  
<br><br>  

### _HPS Clocks_ tab  
 
- Keep all settings in the **Input Clocks** sub-tab at defaults.

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/HPS_InputClocks.png" width="500" />  
<br><br>  

- Select the **Output Clocks** sub-tab and change the following selections from their defaults: 
   - In the **Main PLL Output Clocks** section, change the **Configuration/HPS-to-FPGA user 0 clock frequency** to `123.333333 MHz` 
   - In the **Peripheral PLL Output Clocks** section, change the **QSPI clock frequency** to `370.0 MHz` 

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/HPS_OutputClocks.png" width="500" />  
<br><br>  

### SDRAM tab
   - In the **PHY Settings** sub-tab, set:    
      - **Memory clock frequency** to `400.0 MHz`  
      - **PLL reference clock frequency** to `25MHz`

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_phy_settings.png" width="500" />  
<br><br>  

- Select the **Memory Parameters** sub-tab and set the following: 
   |||  
   | -- | -- |
   |_Parameters_|--|  
   | **Memory device speed grade** | 800.0 MHz |
   | **Total interface width** | 32 (which will automatically update the Number of DQS groups to 4)| 
   | **Row address width** | 15 | 
   | **Column address width** | 10 |   
   |_Memory Initialization Options_|--|  
   | **Memory CAS latency setting** | 7 | 
   | **ODT Rtt nominal value** | RZQ/6 |   

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/HPS_SDRAM_MemParam.png" width="500" />  
<br><br>  

- Select the **Memory Timing** sub-tab and set the values as shown in the figure below:

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/HPS_SDRAM_MemTiming.png" width="500" />  
<br><br>  

- Select the **Board Settings** sub-tab. 
   - In the **Board Skews** section change the setting to match the figure below:

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_board_settings.png" width="500" />  
<br><br>  

- Close the HPS configuration window by clicking the 'x' in the Parameters tab at the top.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/add_hps.png" width="800" />  
<br><br>  


In the **System Contents** tab do the following:
- Double-click in the **hps_io** row **Export** column and call it **hps_0_hps_io**
- Double-click in the **h2f_reset** row **Export** column and call it **hps_0_h2f_reset** (the default value)
- Double-click in the **f2h_cold_reset_req** row **Export** column and call it **hps_0_f2h_cold_reset_req** (the default value)
- Double-click in the **f2h_debug_reset_req** row **Export** column and call it **hps_0_f2h_debug_reset_req** (the default value)
- Double-click in the **f2h_warm_reset_req** row **Export** column and call it **hps_0_f2h_warm_reset_req** (the default value)
- Double-click in the **f2h_stm_hw_events** row **Export** column and call it **hps_0_f2h_stm_hw_events** (the default value)
- Make the following connections as show in the diagram below:  
Note: to make a connection simply click on the circle at the intersection of the horizontal and vertical lines. 

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/PD_HPS_Connections.png" width="700" />  
  
<br>  
<br>  

***
<br>  
<br>  


**[Next - Adding other Peripherals](https://github.com/ArrowElectronics/arrow-sockit/wiki/Adding-other-Peripherals)**  
**[Back to Create Project Framework](https://github.com/ArrowElectronics/arrow-sockit/wiki/Create-Project-Framework)**  
**[Back to GHRD top](https://github.com/ArrowElectronics/arrow-sockit/wiki/Golden-Hardware-Reference-Design-(GHRD))**  