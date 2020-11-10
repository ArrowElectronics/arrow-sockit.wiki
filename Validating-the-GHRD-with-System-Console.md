# Table of Contents

1. [Overview](#overview)
2. [Reference Material](#reference-material)
3. [Prerequisites](#prerequisites)
4. [Controlling LEDs](#controlling-leds)
5. [Reading Push Button State](#reading-push-button-state)
6. [Sending Characters Using JTAG UART](#sending-characters-using-jtag-uart)
7. [Exercising Onchip RAM](#exercising-onchip-ram)
8. [Enabling FPGA to HPS and FPGA to SDRAM bridges](#enabling-fpga-to-hps-and-fpga-to-sdram-bridges)
9. [Controlling HPS LEDs](#controlling-hps-leds)
10. [Exercising HPS SDRAM](#exercising-hps-sdram)

## Overview

System Console is an FPGA system debugging tool that is part of the Quartus II package.

This page demonstrates how to use the System Console to control the development board peripherals:
   * Turn LEDs on and off
   * Read pushbutton values
   * Send characters to console through JTAG UART connection
   * Read and write to the on-chip memory

Note that all the interaction happens between FPGA and System Console running on host PC. There is no software running on HPS.

Note that the examples on this page assume the Arrow !SoCKit GHRD is used.

## Reference Material

For more information about GHRD see [[GSRDGhrd][GHRD Overview]].

For more information about System Console, refer to
   * [[http://www.altera.com/literature/hb/qts/qts_qii53028.pdf?GSA_pos=5&WT.oss_r=1&WT.oss=system%20console][Analyzing and Debugging Designs with the System Console]].
   * [[http://www.altera.com/literature/wp/wp-01170-system-console.pdf?GSA_pos=1&WT.oss_r=1&WT.oss=system%20console%20white%20paper][System Console Whitepaper]]
## Prerequisites

1. Unzip the GHRD archive [[https://s3.amazonaws.com/rocketboards/releases/2016.10/sockit-ghrd/ghrd/sockit_ghrd_16.0.tar.gz][sockit_ghrd_16.0.tar.gz]] to the home folder and use the instructions from [[GSRDCompileHardwareDesign160ArrowSoCKitEdition][Compiling the Hardware Design]] to compile the FPGA design.

2. Program the FPGA using Quartus II Programmer as described in [[GSRD160QuartusProgrammerArrowSoCKitEdition][FPGA Programming with Quartus II Programmer]].

<span style="color: #000000; font-size: 1.385em; line-height: 1em;">Start System Console</span>

1. Start Quartus II
<pre>~/altera/16.0/quartus/bin/quartus</pre>

2. In Quartus II, go to *File -&gt; Open Project* and select the file *~/sockit_ghrd/soc_system.qpf*

3. In Quartus II, start the Qsys window by going to *Tools -&gt; Qsys*

4. When Qsys opens, it will ask for a .qsys file. Browse to*~/sockit_ghrd/soc_system.qsys* and click *Open*

5. In Qsys, go to *Tools -&gt; System Console*

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/system-console-started.png" width="900" />

6. Run the *pwd* command in system console to make sure the current folder is *~/sockit_ghrd/*. If it is not, then execute *cd* command to change the current folder accordingly.

<img alt="system-console-pwd.png" src="%ATTACHURL%/system-console-pwd.png" title="system-console-pwd.png" />

7. Run the GHRD script by typing *source ghrd_sc_script.tcl*

<img alt="system-console-script.png" src="%ATTACHURL%/system-console-script.png" title="system-console-script.png" />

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

<img alt="sc_led.jpg" src="%ATTACHURL%/sc_led.jpg" title="sc_led.jpg" />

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

<img alt="system-console-button.png" src="%ATTACHURL%/system-console-button.png" title="system-console-button.png" />

5. Type the following command to turn off interrupt monitoring:
<pre>irq_monitor_off</pre>

## Sending Characters Using JTAG UART

The <nop>GHRD contains a JTAG UART sof IP core, that can be used to transfer data between FPGA and the host PC. On the host PC, the data is handled by the nios2-terminal application.

1. Start the <b>nios2-terminal</b>application from a NIOS II command shell:
<pre>$ ~/altera/16.0/nios2eds/nios2_command_shell.sh
$ nios2-terminal
</pre>

<img alt="nios-terminal-started.png" src="%ATTACHURL%/nios-terminal-started.png" title="nios-terminal-started.png" />

2. In System Console, type the following commands to send characters to the host PC:
<pre>juart_data_write 0x48
juart_data_write 0x49</pre>

<img alt="system-console-uart.png" src="%ATTACHURL%/system-console-uart.png" title="system-console-uart.png" />

3. The NIOS Console will display the two characters that were sent, spelling the word "HI":

<img alt="nios-terminal-message.png" src="%ATTACHURL%/nios-terminal-message.png" title="nios-terminal-message.png" />
## Exercising Onchip RAM

The <nop>GHRD contains an FPGA Onchip memory soft IP core. The System Console TCL script includes a simple memory test routine that writes some values to random memory locations and reads them back to verify they are correct.

In order to run the memory test for 4 locations, type the following command in the System Console:
<pre>mem_rand_test 4</pre>

<img alt="system-console-memory.png" src="%ATTACHURL%/system-console-memory.png" title="system-console-memory.png" />

## Enabling FPGA to HPS and FPGA to SDRAM bridges

The following two examples require that the FPGA to HPS and FPGA to SDRAM bridges are enabled.

1. Follow the prerequisites for Booting the !SoCKit  : [[ArrowSoCKITEvaluationBoard160LinuxGettingStarted][Booting Linux Using Prebuilt SD Card Image]]

2. Press the warm reset and press any key to halt the uboot autoboot

3. Use the following command to enable the bridges
<pre>run bridge_enable_handoff</pre>

<img alt="bridge_enable.jpg" src="%ATTACHURL%/bridge_enable.jpg" title="bridge_enable.jpg" />

## Controlling HPS LEDs

The GHRD includes a secure JTAG master that is connected to the FPGA2HPS bridge. This allows system console access to any part of the HPS memory map.

The Development Kit has 4 LEDs that are connected to the HPS. They are D10..D13 marked as H_LED 3..0. The LEDs are turned OFF by default.

1. Use the following command to turn all LEDs off:
<pre>hps_led_off</pre>

2. Turn on LED D10 by typing the following command:
<pre>hps_led_on 0x8</pre>

3. Turn on LED D11 by typing the following command:
<pre>hps_led_on 0x4</pre>

4. Turn on LED D12 by typing the following command:
<pre>hps_led_on 0x2</pre>

5. Turn on LED D13 by typing the following command:
<pre>hps_led_on 0x1</pre>

6. Turn all LED on by typing the following command
<pre>hps_led_on 0xf</pre>

<img alt="sc_hps_led.jpg" src="%ATTACHURL%/sc_hps_led.jpg" title="sc_hps_led.jpg" />

## Exercising HPS SDRAM

The <nop>GHRD includes a JTAG master that is connected to the FPGA2SDRAM bridge. This allows System Console direct access to the SDRAM connected to the HPS memory controller. The System Console TCL script includes a simple memory test routine that writes some values to random memory locations and reads them back to verify they are correct.

In order to run the memory test for 4 locations, type the following command in the System Console:
<pre>mem_rand_test_f2s 4</pre>

<img alt="sc_f2s_rand.jpg" src="%ATTACHURL%/sc_f2s_rand.jpg" title="sc_f2s_rand.jpg" />
