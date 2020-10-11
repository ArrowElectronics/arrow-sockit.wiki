# Create the project framework

- Open [Quartus&reg; 18.1](https://www.youtube.com/watch?v=Ah6XQUHTumo) 
- Use the **New Project Wizard** to create a new project. 
- Set the project’s working directory as the path to your project (no spaces in folder or project names). Set the project name to be **system_top**, and click **Next**.

***Note:*** Path shown in the diagram below is a sample location.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/project_name.png" width="500" />  
  
- On the next screen select **Empty project** and click **Next**.  

- On the **Add Files** screen, navigate to the `partial_source` folder in the repository and select the `.v` and `.sdc` files. Click __Open__.  

  ___Note:___ _Only the `.v` file may be visible.  In the File Name category, select __All Files__ to see all files._  

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/add_files.png" width="700" />  
<br>    

- click **Next** to add files.  
  

- On the next screen, select a device. Use the filtering boxes or scroll through the list of available **[Cyclone&reg; V SE](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_51001.pdf) Mainstream** devices to arrive at the **5CSEMA5F31C8** and select it. Then click **Next**, then **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/device_selection.png" width="600" />  
<br><br>  
  
- Add the Analog Devices&reg; libraries to [Quartus Prime](https://www.youtube.com/watch?v=Ah6XQUHTumo)
   - In Quartus, click the __Assignments__ drop-down menu and select __Settings__
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/assignment_settings.png" width="300" />

   - Select the ___IP Catalog Search Locations___ in the left margin under the ___IP Settings___
   - In both panes, add the `\<path to the cloned repository folder\>/library` as shown below.
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/IP_search_path.png" width="700" />  
<br><br>  

   - Click __OK__.
<br>  
<br>  


***

<br>  
<br>  

**[Next - Create Processor System](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-hps)**  
**[Back to Datastorm DAQ GHRD Top Level Files](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-top-level-files)**  
**[Back to GHRD top](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-Hardware-Reference-Design)**  