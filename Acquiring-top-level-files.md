# Required Top-Level Files

In order to simplify the process, we provide 3 top-level files which are specific to the _SoCKit_.

This section describes how to download these design files from the github repository and create the project from the ground up.

Files needed:

| File | Description |
| --- | --- |
|sockit_ghrd_top.v | top-level Verilog file |
|sockit_ghrd_assign.tcl| Pin Assignment |
|sockit_ghrd_timing.sdc | Timing Constraints |
|ip sub-folder| custom IP |
  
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
- create and navigate to a selected directory where the project will be stored. we will use a directory named intel_trn for this workshop 
  
        $ cd <path>/intel_trn 
  
- exec the clone command and navigate to the hdl sub-folder
 
        $ git clone https://github.com/ArrowElectronics/hdl.git

        $ cd hdl 
  
- then do the following to update the files in the working tree...  
 
        $ git checkout R20.1_SOCKIT  

- The project files are located in the projects/arrow_ghrd/partial_source sub-folder


  

***


<br>  

**[Next - Create Project Framework](https://github.com/ArrowElectronics/arrow-sockit/wiki/Create-Project-Framework)**  
**[Back to Golden Hardware Reference Design](https://github.com/ArrowElectronics/arrow-sockit/wiki/Golden-Hardware-Reference-Design-(GHRD))**