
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
   |--|--|  
   | **Memory device speed grade** | 800.0 MHz |
   | **Total interface width** | 32 (which will automatically update the Number of DQS groups to 4)| 
   | **Row address width** | 15 | 
   | **Column address width** | 10 |   
   | **Memory CAS latency setting** | 5 | 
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

- Click **Finish**.

In the **System Contents** tab do the following:
- Double-click in the **hps_io** row **Export** column and call it **hps_0_hps_io**,
- Double-click in the **h2f_reset** row **Export** column and call it **hps_0_h2f_reset**,
- Make the following connections as show in the diagram below:

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/PD_HPS_Connections.png" width="700" />  
  
<br>  
<br>  

***
<br>  
<br>  


**[Next - Create Processor System](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-hps)**  
**[Back to Create Project Framework](https://github.com/ArrowElectronics/arrow-sockit/wiki/Create-Project-Framework)**  
**[Back to GHRD top](https://github.com/ArrowElectronics/arrow-sockit/wiki/Golden-Hardware-Reference-Design-(GHRD))**  