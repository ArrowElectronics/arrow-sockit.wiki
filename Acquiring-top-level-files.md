# Required Top-Level Files

In order to simplify the process, we provide 3 top-level files which are specific to the _SoCKit_.

This section describes how to download these design files from the github repository and create the project from the ground up.

Files needed:

| File | Description |
| --- | --- |
|system_top.v | top-level Verilog file |
|tei0022_system_assign.tcl| Pin Assignment |
|system_constr.sdc | Timing Constraints |
|ad40xx_system_assign.tcl| Supplemental Pin Assignment for AD40XX Reference Design|
  
## Acquiring Source Files  
  
### 1 - Launch a Shell that can execute **git** commands

- The starting source files are located in a "repository" on GitHub. You need to have an environment that can execute **git** commands.
  If you have this already you can skip this step, otherwise you can install Git for Window. 
  - Go to this site to download and install [Git for Windows](https://gitforwindows.org/)  
  - Once complete launch **git bash**  
        <img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/GitBashIcon.png" width="100" />
<br><br>
The shell will look like this:  
        <img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/GitBash.png" width="600" />
<br><br>

### 2 - Clone the HDL repository  
- create and navigate to a selected directory where the project will be stored  
  
        $ cd <path to project location on your machine> 
  
- exec the clone command  

 
        $ git clone https://github.com/ArrowElectronics/hdl.git 
  
- then do the following to update the files in the working tree...  

        $ cd hdl  
        $ git checkout R20.1_SOCKIT  

- The 3 files listed above are in <path to project location on your machine>/hdl/projects/arrow_ghrd/tei0022/partial_source

## Quartus Prime tools 
In addition to these files, the user must have downloaded and installed the Intel&reg; Quartus&reg; Prime Software; either the Standard or Lite versions will work. This lab was done with Lite Edition version 20.1.  

This link is to a video called [Introduction to Using the Intel® Quartus® Prime Software](https://www.youtube.com/watch?v=Ah6XQUHTumo) (uses the Standard Edition but it applies to the Lite as well).   


This is the link to [Download Quartus Prime 20.1 Lite Edition](https://fpgasoftware.intel.com/?edition=lite).
Verify that the **Lite Edition** and **20.1** are selected, then follow instructions to download and install.  
  
<br>  
  

***


<br>  

**[Next - Create Project Framework](https://github.com/ArrowElectronics/arrow-sockit/wiki/Create-Project-Framework)**  
**[Back to Golden Hardware Reference Design](https://github.com/ArrowElectronics/arrow-sockit/wiki/Golden-Hardware-Reference-Design-(GHRD))**