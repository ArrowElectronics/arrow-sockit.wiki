### _Peripheral Pins_ tab 
   Set the peripheral pins as follows, leave all others at their default (unused):   

   ||||  
   |---|---|---|  
   | Ethernet Media Access Controller |_EMAC1 pin_ to **HPS I/O Set 0**| _EMAC1 mode_ to **RGMII**|  
   | Quad SPI Flash Controller | _QSPI pin_ to **HPS I/O set 0** | _QSPI mode_ to **1SS**|  
   | SD/MMC Controller | _SDIO pin_ to **HPS I/O Set 0** | _SDIO mode_ to **4-bit Data** |  
   | USB Controller | _USB1 pin_ to **HPS I/O Set 0** | _USB1 PHY interface mode_ to **SDR with PHY clock output mode** |  
   | SPI Controller | _SPIM0 pin_ to **HPS I/O set 0** | _SPIM0 mode_ to **Single Slave Select** |  
   | SPI Controller | _SPIM1 pin_ to **HPS I/O set 0** | _SPIM1 mode_ to **Single Slave Select** |  
   | UART Controller | _UART0 pin_ to **HPS I/O set 0** | _UART0 mode_ to **No Flow Control** |  
   | I2C Controller | _I2C1 pin_ to **HPS I/O Set 0** | _I2C1 mode_ to **I2C** |  

<img src="https://github.com/.../peripheral_pins.png" width="700" />  
<br><br>   

- Scroll down to the bottom of the **Peripheral Pins** window until the **Peripheral Mux Table** is visible.  
- Scroll the table to the right until the GPIO column is visible and click the following pins:
  - GPIO00  
  - GPIO09  
  - GPIO35  
  - GPIO40-44  
  - GPIO48  
  - GPIO53-59  
  - GPIO61  
  - GPIO65

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/peripheral_mx_table.png" width="800" />  
<br><br>  
 
- Select the **HPS Clocks** tab and keep all settings in the **Input Clocks** sub-tab at defaults.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/input_clocks.png" width="500" />  
<br><br>  

- Select the **Output Clocks** sub-tab and change the following selections from their defaults: 
   - In the **Main PLL Output Clocks** section, change the **Configuration/HPS-to-FPGA user 0 clock frequency** to `80.0 MHz` 
   - In the **HPS-to-FPGA User Clocks** section, check only the box for **Enable HPS-to-FPGA user 1 clock**

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/output_clocks.png" width="500" />  
<br><br>  

- Select the **SDRAM** tab. 
   - In the **PHY Settings** sub-tab, set:    
      - **Memory clock frequency** to `333.3 MHz`  
      - **PLL reference clock frequency** to `25MHz`

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_phy_settings.png" width="500" />  
<br><br>  

- Select the **Memory Parameters** sub-tab and set the following: 
   |||  
   |--|--|  
   | **Memory device speed grade** | 800.0 MHz |
   | **Total interface width** | 32 (which will automatically update the Number of DQS groups to 4)| 
   | **Row address width** | 16 | 
   | **Column address width** | 10 |   
   | **Memory CAS latency setting** | 5 | 
   | **ODT Rtt nominal value** | RZQ/6 |   
   | **Memory write CAS latency setting** | 5 |

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_memory_parameters.png" width="500" />  
<br><br>  

- Select the **Memory Timing** sub-tab and set the values as shown in the figure below:

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_memory_timing.png" width="500" />  
<br><br>  

- Select the **Board Settings** sub-tab. 
   - In the **Board Skews** section change the setting to match the figure below:

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_board_settings.png" width="500" />  
<br><br>  

- Click **Finish**.

In the **System Contents** tab do the following:
- Rename the **clk_0** module to **sys_clk** by right click the name -> Rename,
- Rename the **hps_0** module to **sys_hps**, 
- Double-click in the **memory** row **Export** column and call it **sys_hps_memory**,
- Double-click in the **hps_io** row **Export** column and call it **sys_hps_hps_io**,
- Double-click in the **h2f_reset** row **Export** column and call it **sys_hps_h2f_reset**,
- Double-click in the **sys_clk/clk_in** Export column and rename it **sys_clk**,
- Double-click in the **sys_clk/clk_in_reset** Export column and rename it **sys_rst**,
- Connect the **h2f_user1_clock** to the **f2h_sdram0_clock**, **f2h_sdram1_clock**, **f2h_sdram2_clock**, **h2f_axi_clock**, **f2h_axi_clock**, and **h2f_lw_axi_clock**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sys_hps.png" width="700" />  
  
<br>  
<br>  

***
<br>  
<br>  

**[Next - Adding Display IP](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-add-display)**  
**[Back to Create the Project Framework](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-project)**  
**[Back to GHRD Top](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-Hardware-Reference-Design)** 
