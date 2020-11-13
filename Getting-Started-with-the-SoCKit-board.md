1.1	Acquiring Cyclone V SoCKit
To order a SoCKit please click on the link below
Order a SoCKit from Arrow Electronics

< img BoardAngled.png >

1.4	Get the Cyclone V SoCKit ready for the Labs (Complete this at the Workshop)
Please connect cables to the connectors shown in the diagram below. All cables are provided in your SoCKit.
•	Connect the micro or mini (Rev E) USB cable to the USB host connector on your laptop and to the USB Blaster II connector on the SoCKit.
•	Connect the Power Supply to the Power connector on the SoCKit.  Do not power on the board at this time.
 
There are a few jumpers that require configuring before proceeding with the labs.
•	BOOTSEL[2..0] jumpers.  These should be configured as "100" to select boot from SD card 3.3V
•	CLKSEL[1..0] jumpers.  These should be configured as "00" for the slowest HPS peripheral clock speed option.

Please ensure that the jumpers are configured as indicated below.
 
	
Modify the default MSEL bit settings.  The board needs to be set to configure in the FPPx32, fast, compressed mode. This will allow u-boot to configure the FPGA.

•	SW6 is located on the bottom side of the SoCKit. 
•	Please change MSEL[0:4] to 01010.

 




Verify that the JTAG chain is correctly configured. The JTAG chain switch is located to the right of the green audio connector. 
•	HSMC_EN should be disabled (left position) and the HPS_EN should be enabled (right position).

 

1.5	Install the USB Blaster II Device Driver (Complete if you didn’t install with Quartus Prime in section 1.2)
•	Turn your SoCKit on by pressing the red power button next to the power connector. 
•	Open a NIOS II 19.1 Command Shell, select   -> All Programs -> Intel PSG 19.1.0.211 Lite Edition -> NIOS II EDS 19.1.0.211  -> NIOS II 19.1 Command Shell
•	 Type jtagconfig at the prompt and press enter.

 

•	If the jtagconfig command fails (“No JTAG hardware available”message) , then complete the following steps:

o	Press the Windows Start button.  Enter devmgmt.msc.  Press enter to open the Device Manager.   

 
o	Navigate to Other Devices in the Device Manager. Expand it to see Unknown Device
o	Right click on Unknown Device. Select Update Driver Software.

 
o	Select Browse my computer for driver software.

 
o	Specify the driver software location.  Press Next.

 

o	Click Install on the next Screen

 
o	Wait for the driver to complete its installation.  Press Close.  Notice that device is considered to be Unconfigured.

 
o	Open a NIOS II 19.1 Command Shell, select   -> All Programs -> Intel PSG 19.1.0.211 Lite Edition -> NIOS II EDS 19.1.0.211  -> NIOS II 19.1 Command Shell
o	Type jtagconfig at the prompt and press enter.

