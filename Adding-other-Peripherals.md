Other peripherals which the user may find useful are added and the finishing touches are done to the [Platform Designer](https://www.youtube.com/watch?v=6srZw3kGXA8&list=PL0pU5hg9yniZ2ka-XBXROXNR0pAEAEFCB&index=12) build.

[Add System ID Peripheral](#add-the-System-id-peripheral-ip)\
[Add JTAG UART](#add-jtag_uart-ip)\
[Add DIP Switch IP](#add-dip-switch-ip)\
[Add LED IP](#add-led-ip)\
[Add Push Button IP](#add-push-button-ip)\
[Assign Base Addresses and Interrupt Numbers](#assign-base-addresses-and-interrupt-numbers)

## Add the System ID Peripheral IP
- Find the **System ID Peripheral** in the [IP Catalog](https://www.intel.com/content/www/us/en/programmable/quartushelp/18.1/index.htm#hdl/mega/mega_view_megawiz.htm). 
- Double-click it to add it to the **System Contents**. 
- In the wizard, make the following settings and change the **32 bit System ID** parameter to `0xacd51302`
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/system_id.png" width="600" /> 

- Rename it **sysid_qsys**.  
- Connect its **clk** port to **clk_0/clk** spine.  
- Connect its **reset** port to the **clk_0/clk_reset** spine.  
- Leave the **control_slave** bus disconnected for now, this will be connected later.  
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/system_id_connections.png" width="700" /> 

## Add jtag_uart IP
- Find the **JTAG UART Intel FPGA IP** in the [IP Catalog](https://www.intel.com/content/www/us/en/programmable/quartushelp/18.1/index.htm#hdl/mega/mega_view_megawiz.htm). 
- Double-click it to add it to the **System Contents**. 
- Click **Finish**.
- Rename it **jtag_uart**. 
- Connect its **clk** port to **h2f_user1_clock** spine. 
- Connect its **reset** port to the **sys_clk/clk_reset** spine. 
- Connect its **avalon_jtag_slave** bus to the **sys_hps/h2f_lw_axi_master** bus.
- Connect its **irq** port to both **sys_hps/f2h_irq0** and **sys_hps/f2h_irq1** ports

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/jtag_uart_connections.png" width="700" /> 


## Add DIP Switch IP
- Find the **PIO IP** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- Set the Width to `2` and the Direction to `Input`
- Check both boxes in the **Edge capture register** section and set the **Edge Typ:** to **ANY**
- Check the **Generate IRQ** box and set the **IRQ Type:** to **LEVEL**
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/dip_switch.png" width="600" /> 

- Rename it **dipsw_pio**. 
- Connect its **clk** port to **h2f_user1_clock** spine. 
- Connect its **reset** port to the **sys_clk/clk_reset** spine. 
- Connect its **s1** bus to the **sys_hps/h2f_lw_axi_master** bus.
- Connect its **irq** port to both **sys_hps/f2h_irq0** and **sys_hps/f2h_irq1** ports
- Double-Click in the Export column of **external_connections** and press the **enter** key

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/dip_switch_connections.png" width="700" /> 


## Add LED IP
-Find the **PIO IP** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- Set the Width to `2` and the Direction to **Output**
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/led.png" width="600" /> 

- Rename it **led_pio**. 
- Connect its **clk** port to **h2f_user1_clock** spine. 
- Connect its **reset** port to the **sys_clk/clk_reset** spine. 
- Connect its **s1** bus to the **sys_hps/h2f_lw_axi_master** bus.
- Double-Click in the Export column of **external_connections** and press the **enter** key

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/led_connections.png" width="700" /> 


## Add Push Button IP
-Find the **PIO IP** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- Set the Width to **1** and the Direction to **Input**
- Check the **Synchronously capture** boxe in the **Edge capture register** section and set the Edge Type to **FALLING**
- Check the **Generate IRQ** box and set the IRQ Type to **EDGE**
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/push_button.png" width="600" /> 

- Rename it **button_pio**. 
- Connect its **clk** port to **h2f_user1_clock** spine. 
- Connect its **reset** port to the **sys_clk/clk_reset** spine. 
- Connect its **s1** bus to the **sys_hps/h2f_lw_axi_master** bus.
- Connect its **irq** port to both **sys_hps/f2h_irq0** and **sys_hps/f2h_irq1** ports
- Double-Click in the Export column of **external_connections** and press the **enter** key

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/push_button_connections.png" width="700" /> 


## Assign Base Addresses and Interrupt Numbers

Normally, IP base addresses are assigned by performing this step. From the [Platform Designer](https://www.youtube.com/watch?v=6srZw3kGXA8&list=PL0pU5hg9yniZ2ka-XBXROXNR0pAEAEFCB&index=12) menu bar, select `System -> Assign Base Addresses`.
**BUT** in this case, we need to assign the base addresses manually and lock them because the Linux device tree is expecting them to be assigned at specific addresses. To do this double-click the address in the **Base** column and modify it, then click the open **lock** icon to the left of it.  
  
Make the following assignments  
  
| Port | Base Address | Interrupt (if applicable) |
|------|--------------|-----------|
| axi_dmac_0 | 0x0009_0000 | IRQ #4 |   
| axi_hdmi_tx_0 | 0x000a_0000 | N/A |
| sys_id | 0x0001_0000 | N/A |
| jtag_uart | 0x0001_0010 | IRQ #0 |
| dipsw_pio | 0x0001_0030 | IRQ #2 |
| led_pio | 0x0001_0040 | N/A |
| button_pio | 0x0001_0020 | IRQ #1|    
  
<br>  

  

<!--  
   - Assign axi_dmac_0 to Base address 0x0009_0000 and IRQ #4
   - Assign axi_hdmi_tx_0 to Base address 0x000a_0000
   - Assign sys_id to Base address 0x0001_0000
   - Assign jtag_uart to Base address 0x0001_0010 and IRQ #0
   - Assign dipsw_pio to Base address 0x0001_0030 and IRQ #2
   - Assign led_pio to Base address 0x0001_0040
   - Assign button_pio to Base address 0x0001_0020 and IRQ #1  
-->  

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/base_address.png" width="850" /> 

## Conclude settings in Platform Designer

If there are no messages in red color (or error messages), do the following:
- Click the **Generate HDL** button in the bottom right of the window, 
- Click **Generate** in the **Generation window** that pops up,
- Click **Close** in the **Save System** window,
- Click **Close** when the **Generate** window finishes.
- Optionally, close the [Platform Designer](https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-platform-designer_18_1.pdf) by clicking **Finish**.


<br>  

***  
<br>  
<br>  

**[ Next - Creating Top-Level Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-top-level)**  
**[Back to Adding Display IP](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-add-display)**  
**[Back to GHRD Top](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-Hardware-Reference-Design)** 