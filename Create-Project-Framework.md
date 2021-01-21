# Create the project framework

## Launch [Quartus&reg; 20.1](https://www.youtube.com/watch?v=Ah6XQUHTumo) 

- Open a shell (Ctrl + Alt + T)

        $ ~/intelFPGA_lite/20.1/quartus/bin/quartus &

## Use the **New Project Wizard** to create a new project. 

- Open the New Project Wizard

        File --> New Project Wizard

- Set the project’s working directory to **/home/soceds/socfpga-workshop/socfpga_hw_workshop/sockit_ghrd**. Set the project name to be **sockit_ghrd**, and the top-level design entity to **sockit_ghrd_top** and click **Next**.

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/NewProjWizard.png" width="800" />  
  
- On the next screen select **Empty project** and click **Next**.  

- On the **Add Files** screen select the `.v` and `.sdc` files. Click __Open__.  

  ___Note:___ _Only the `.v` file may be visible.  In the File Name category, select __All Files__ to see all files._  

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/AddFiles.png" width="700" />  
<br>    

- click **Next** to add files.  
  

- On the next screen, select a device. Use the filtering boxes or scroll through the list of available **[Cyclone&reg; V SX](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_51001.pdf)** devices to arrive at the **5CSXFC6D6F31C6** and select it. Then click **Next**, then **Finish**.

<img src="https://github.com/ArrowElectronics/arrow-sockit/blob/master/hardware_lab/SelectDevice.png" width="700" />  
<br><br>  
  

***

<br>  
<br>  

**[Back to - Building the Golden Hardware Reference Design (GHRD)](Golden-Hardware-Reference-Design-(GHRD))**  
**[Next - Create Processor System](https://github.com/ArrowElectronics/arrow-sockit/wiki/Creating-Processor-System)**  
**[Back to - GHRD top](https://github.com/ArrowElectronics/arrow-sockit/wiki/Golden-Hardware-Reference-Design-(GHRD))**    