## Top-Level design

- In [Quartus Prime](https://www.youtube.com/watch?v=f2UQjNAfcOY), Add the additional required files to the project.

   - `Click Project -> Add/Remove Files` in Project... 
   - Navigate to the project folder and add the following files. 

| File | Description |
| --- | --- |
|sockit_ghrd/synthesis/sockit_ghrd.qip | Platform Designer IP reference file |
|ip/edge_detect/altera_edge_detector | edge detect verilog source file |

- Click **OK** in the **Settings - system_top** window.

## Add assignments

- Perform the **Analysis & Synthesis** <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/synthesis_symbol.png" width="25" valign="middle" /> step to be able to add pin assignments,
- Open a Tcl Console in [Quartus Prime](https://www.youtube.com/watch?v=f2UQjNAfcOY) by selecting `View -> Utility Windows -> Tcl Console`,
   - At the tcl prompt, type  
  
    `$ source sockit_ghrd_assign.tcl`

- This will assign all pins for the project. There are a few hundred so this will take a few minutes to complete.

- Finish compiling the project by pressing the __Start Compilation__ symbol <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/compile_symbol.png" width="20" valign="middle" />.

## Convert the FPGA image file to the Raw Binary Format (RBF)

1. Open a Nios II Embedded Command Shell

        $ ./intelFPGA_lite/20.1/nios2eds/nios2_command_shell.sh

2. Navigate to the FPGA image folder

        $ cd path/intel_trn/hdl/projects/arrow_ghrd/partial_source/output_files 

3. Convert the FPGA image file to the RBF format

        $ quartus_cpf -c -o bitstream_compression=on sockit_ghrd_top.sof soc_system.rbf
  
<br>  

***
<br>  

**[Next - Validating the GHRD with System Console](https://github.com/ArrowElectronics/arrow-sockit/wiki/Validating-the-GHRD-with-System-Console)**   
**[Back to Making Connections in Platform Designer](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-finish-qsys)**  
**[Back to Building the GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-Hardware-Reference-Design)**


