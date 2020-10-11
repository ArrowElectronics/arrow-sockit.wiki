## Top-Level design

- In [Quartus Prime](https://www.youtube.com/watch?v=f2UQjNAfcOY), Add the **system_bd.qsys** to the project.
   - `Click Project -> Add/Remove Files` in Project... 
   - Navigate to the project folder and select the **system_bd.qsys** file and click **Open**,
   - Click **OK** in the **Settings - system_top** window.

- Perform the **Analysis & Synthesis** <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/synthesis_symbol.png" width="25" valign="middle" /> step to be able to add pin assignments,
- Open a Tcl Console in [Quartus Prime](https://www.youtube.com/watch?v=f2UQjNAfcOY) by selecting `View -> Utility Windows -> Tcl Console`,
   - At the tcl prompt, type    
    `$ source \<repository location\>/hdl/projects/arrow_ghrd/tei0022/partial_source/tei0022_system_assign.tcl`

- Finish compiling the project by pressing the __Start Compilation__ symbol <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/compile_symbol.png" width="20" valign="middle" />.
  
<br>  

***
<br>  

**[Next - Build Linux / Devicetree](https://github.com/ArrowElectronics/data-storm-daq/wiki/TEI0022-Build-Linux-&-the-Devicetree)**   
**[Back to Making Connections in Platform Designer](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-finish-qsys)**  
**[Back to Building the GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-Hardware-Reference-Design)**


