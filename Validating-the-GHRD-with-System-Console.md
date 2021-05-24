# Table of Contents

1. [Overview](#overview)
2. [Reference Material](#reference-material)
3. [Program the FPGA](#program-the-fpga)
4. [Start System Console](#start-system-console)
5. [Controlling LEDs](#controlling-leds)
6. [Reading Push Button State](#reading-push-button-state)
7. [Sending Characters Using JTAG UART](#sending-characters-using-jtag-uart)
8. [Exercising Onchip RAM](#exercising-onchip-ram)

## Overview

System Console is an FPGA system debugging tool that is part of the Quartus Prime package.

This page demonstrates how to use the System Console to control the development board peripherals:
   * Turn LEDs on and off
   * Read pushbutton values
   * Send characters to console through JTAG UART connection
   * Read and write to the on-chip memory

Note that all the interaction happens between FPGA and System Console running on host PC. There is no software running on HPS.

## Reference Material

For more information about System Console, refer to
   * [Analyzing and Debugging Designs with the System Console](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/ug/ug_system_console.pdf).
   * [System Console Whitepaper](https://www.intel.fr/content/dam/www/programmable/us/en/pdfs/literature/wp/wp-01170-system-console.pdf)

## Program the FPGA

1. Open Quartus&reg; 20.1

2. Open the Programmer. Tools --> Programmer

3. Program the FPGA. Processing --> Start

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/ProgramFPGA.png" width="900" />

## Start System Console

1. In Quartus Prime, go to *File -&gt; Open Project* and select the file *~/sockit_ghrd/sockit_ghrd_top.qpf*

2. In Quartus Prime, open the System Console window by going to Tools --> System Debugging Tools --> System Console

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/system-console-started.png" width="900" />


3. Run the GHRD script by typing *source ghrd_sc_script.tcl* in the _Tcl Console_

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/system-console-script.png" width="900" />

## Controlling LEDs

The Development Kit has 4 LEDs that are connected to the FPGA. They are D14..D17 marked as LED 3..0. The LEDs are turned OFF by default.

1. Use the following command to turn all LEDs off:
<pre>led_off</pre>

2. Turn on LED D14 by typing the following command:
<pre>led_on 0x8</pre>

3. Turn on LED D15 by typing the following command:
<pre>led_on 0x4</pre>

4. Turn on LED D16 by typing the following command:
<pre>led_on 0x2</pre>

5. Turn on LED D17 by typing the following command:
<pre>led_on 0x1</pre>

6. Turn all LED on by typing the following command
<pre>led_on 0xF</pre>

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/sc_led.jpg" width="900" />

## Reading Push Button State

The Development Kit has two push buttons that are connected to the FPGA. The are marked as KEY0 and KEY1.

1. Type the following command to clear the parallel I/O (PIO) data register:
<pre>button_data_read_clear</pre>

2. Type the following command to enable interrupts from push button KEY1:
<pre>button_intr_enable 0x1</pre>

3. Type the following command to start the interrupt monitoring in System Console:
<pre>irq_monitor_on</pre>

System Console will read the push button interrupt status every five seconds and display it on the console. It will initially show the button as not pressed.

4. Press button KEY1 on the development board. The irq monitor will indicate that the button is pressed until a *button_data_read_clear* will be run to clear the status.

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/system-console-button.png" width="900" />

5. Type the following command to turn off interrupt monitoring:
<pre>irq_monitor_off</pre>

## Sending Characters Using JTAG UART

The <nop>GHRD contains a JTAG UART soft IP core, that can be used to transfer data between FPGA and the host PC. On the host PC, the data is handled by the nios2-terminal application.

1. Start the Nios II Command shell. Open a shell and at the prompt type

        $ ~/intelFPGA_lite/20.1/nios2eds/nios2_command_shell.sh

2. Start the **nios2-terminal** application from a NIOS II command shell:

        $ nios2-terminal

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/nios-terminal-started.png" width="900" />

3. In System Console, type the following commands to send characters to the host PC:
<pre>juart_data_write 0x48
juart_data_write 0x49</pre>

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/system-console-uart.png" width="900" />

4. The NIOS Console will display the two characters that were sent, spelling the word "HI":

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/nios-terminal-message.png" width="900" />

## Exercising Onchip RAM

The <nop>GHRD contains an FPGA Onchip memory soft IP core. The System Console TCL script includes a simple memory test routine that writes some values to random memory locations and reads them back to verify they are correct.

In order to run the memory test for 4 locations, type the following command in the System Console:
<pre>mem_rand_test 4</pre>

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/system-console-memory.png" width="900" /><br><br>

**[Next - Building a Custom Linux BSP for SoC FPGA Systems Using the Yocto Project](Building-a-Custom-Linux-BSP-for-SoC-FPGA-Systems-Using-the-Yocto-Project)**   
**[Back to - Creating top level design](Creating-top-level-design)**

**[Back to -  Designing with Custom SoC FPGAs](Custom-SoC-FPGA-Workshop)**

