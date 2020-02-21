# Section 2:  Installing the GUI

## 2.1 Minimum System Requirements

Hardware and software requirements are explained below.

### 2.1.1 Hardware requirement

• Personal computer using a Pentium IV processor or higher, which runs at 2.0 GHz or faster
• 4 GB RAM
• 700 MB free space on the hard drive for installation (including example project folder). 
• Enough space on hard drive if MCS are going to be performed. For instance, 4 GB of additional free space on the hard drive is required in order to store the outputs of a run with 10,000 simulations for a 2-year run, to visualize the outputs and have a successful post-processing analyses. This is the most extreme case where user has observed data for all the constituents. This is just an example of the required space to provide the user with an insight into the space requirement for WetQual GUI run and analyses. 

### 2.1.2 Software requirement:

•	Windows operating system (Windows 7 or higher version).  
•	Microsoft .NET Framework 4.5.2 or higher version.
•	MATLAB® Compiler Runtime R2017a (9.2) (see section 2.2 for its installation).
(Only needed for the Stochastic Model. If user will not run any stochastic simulations, then there is no need to install this.)
 
## 2.2	MATLAB Runtime installation
1.	If MATLAB® 2017a or MATLAB® Compiler Runtime R2017a (9.2) is already installed on the computer, user can skip steps 2-5 below and move to GUI installation in section 2.3.
2.	MATLAB® Compiler Runtime R2017a (9.2) is freely available on MATLAB® website (MATLAB Compiler). User needs to download MATLAB® Compiler Runtime R2017a (9.2) software. User has to make sure that downloaded file name is “MCR_R2017a_win64_installer.exe”. User needs to double click the file to start the installation. During the installation, if any warning or permission requests shows up, user should select “Yes” or “Accept” to continue the installation. After Matlab Runtime installer extracts necessary files (Figure 2.1), user needs to click Next button to continue installation (Figure 2.2).

 ![Matlab Runtime installer unzip dialog box](https://github.com/USEPA/WetQual-GUI/blob/master/Wiki_IMG/Figure_2_1.jpg)

          Figure 2.1
 ![Matlab Runtime installer dialog box](https://github.com/USEPA/WetQual-GUI/blob/master/Wiki_IMG/Figure_2_2.jpg)

          Figure 2.2

3.	On the next window, user will be asked for MATLAB Runtime installation folder location. It is advised to keep the default folder (Figure 2.3). The license agreement that will appear on the next screen must be accepted to be able to install MATLAB® Compiler Runtime (Figure 2.4).
 
![Matlab Runtime installer folder selection dialog box](https://github.com/USEPA/WetQual-GUI/blob/master/Wiki_IMG/Figure_2_3.jpg)

         Figure 2.3

 ![Matlab Runtime installer License Agreement dialog box](https://github.com/USEPA/WetQual-GUI/blob/master/Wiki_IMG/Figure_2_4.jpg)
         
         Figure 2.4

4.	 On the next window, when user clicks “install” button, MATLAB Runtime installation will start, which can take several minutes depending on the computer speed (Figure 2.5 and Figure 2.6). 

 ![Matlab Runtime installer process dialog box](https://github.com/USEPA/WetQual-GUI/blob/master/Wiki_IMG/Figure_2_5.jpg)
 
          Figure 2.5

 ![Matlab Runtime installer confirmation dialog box](https://github.com/USEPA/WetQual-GUI/blob/master/Wiki_IMG/Figure_2_6.jpg)
 
          Figure 2.6

5.	After the installation is successfully completed, click the Finish button to close the installation window (Figure 2.7). 

 ![Matlab Runtime installer confirmation dialog box](https://github.com/USEPA/WetQual-GUI/blob/master/Wiki_IMG/Figure_2_7.jpg)

          Figure 2.7

## 2.3	GUI Installation
1.	 All the previous versions of the GUI must be uninstalled before installing the GUI (i.e., “WetQual_Install.msi”), using “Add/Remove Programs in Programs and Features” under Control Panel.
2.	 Double click the “WetQual_Install.msi” and the following dialog window will appear (Figure 2.8). 

 ![WetQual_GUI Setup wizard](https://github.com/USEPA/WetQual-GUI/blob/master/Wiki_IMG/Figure_2_8.jpg)

          Figure 2.8

3.	 Click “Next”, then choose the installation folder. The default folder, “C:\WetQual\” is recommended (Figure 2.9). 

 ![WetQual_GUI Setup wizard: Select Installation Folder](https://github.com/USEPA/WetQual-GUI/blob/master/Wiki_IMG/Figure_2_9.jpg)

          Figure 2.9

4.	 Click “Next” and user will be asked to confirm installation as appears in the next dialog (Figure 2.10).

 ![WetQual_GUI Setup wizard: Select Installation Folder](https://github.com/USEPA/WetQual-GUI/blob/master/Wiki_IMG/Figure_2_10.jpg)

          Figure 2.10

## 2.4	Structure of the Installation Folder
Under the WetQual installation folder, user will see two folders, named “InputOutput”, and “Observations” Figure 2.11). 

 ![Structure of the Installation Folder](https://github.com/USEPA/WetQual-GUI/blob/master/Wiki_IMG/Figure_2_11.jpg)
  
          Figure 2.11

The “InputOutput” folder contains all the input files required for running WetQual listed below. When a new project is created, GUI will initially copy those files from the installation source files. User needs to update those with his/her own data. Only short descriptions of those files are given below. Detailed descriptions and formats of input/output files and all the model parameters are explained later in relevant sections. The GUI is interactive in reading necessary files and generating outputs. 
•	1_input_control.txt: This file acts as a master (control) file for running WetQual in which the names of the required input files needs to be provided. The name of the file “1_input_control.txt” should not be changed.  The GUI requires the following six input files as shown in Figure 2.12.

 ![Contents of the input control file](https://github.com/USEPA/WetQual-GUI/blob/master/Wiki_IMG/Figure_2_12.jpg)
  
Figure 2.12

•	10_basic_parameters.txt: This input file provides basic parameters of WetQual (i.e., model parameters that are not calibrated or considered random during stochastic simulations). 
•	11_initial_concentration.txt: Initial concentrations of nitrogen (N), phosphorus (P), total suspended sediment (TSS) and carbon (C) are provided to WetQual within this file. 
•	12_hydro_climate.txt: The time series of hydro-climate input forcings are read and imported to WetQual with this file. 
•	13_input_concentrations.txt: Time series of nutrient concentrations in incoming flow.
•	14_generated_parameters.txt: Some of the WetQual parameters related to N, P, TSS processes which are considered to be random in stochacstic mode or need calibration in deterministic mode are provided in this file. Each row represents one parameter set. If deterministic run is selected, there will be only one row of data. User does not need to prepare this file externally. GUI populates the parameter values from selected distributions. This is explained in more detail later.
•	15_generated_parameters_carbon.txt: This file is very similar to “14_generated_parameters.txt”. It has parameters related to carbon.
If user has observed data for any of the model output variables (e.g. suspended sediment concentration in water column, nitrate concentration in aerobic sediment layer, etc.), then the files containing such data should be copied under the “Observations” folder. See Table A. 6 in the Appendix for a list of WetQual output filenames. During “Post-processing”, the GUI looks for the exact same filename as a particular output in “Observations” folder. For example, if the user wants to see NO3w post-processing results, the file “108_obs_NO3w.txt” should be located under “Observations” folder (Figure 2.13). The formats of the observed files are explained in Section 3.6.2.

 ![Observation files](https://github.com/USEPA/WetQual-GUI/blob/master/Wiki_IMG/Figure_2_13.jpg)
 
Figure 2.13

 Users need to download example data set separately because of its large size. The downloaded “Example Project” folder includes “Deterministic example” and “Stochastic example” folders. The “Example Project” folder can be copied anywhere on the hard drive. 
The installation folder “WetQual_Install” will come with some other files which are automatically generated as complementary files of the GUI (Figure 2.14).  A desktop icon is created to run WetQual, once installation is successfully completed. 

 ![Other files under the installation files](https://github.com/USEPA/WetQual-GUI/blob/master/Wiki_IMG/Figure_2_14.jpg)
  
Figure 2.14

## 2.5	Preparing Input Files for GUI
It is strongly recommended that the input files are prepared before getting started with the GUI. Sample input files are provided under the “Example Project” folder. An excel file named “Sample_InputFiles_for_WetQual.xls” which includes all necessary input files is also provided under the “Example Project” folder. User can find each sample input file in separate sheets named with the input file name. 
Since the GUI has the capability of automatically generating the files “14_generated_parameters.txt” and “15_generated_parameters_carbon.txt”, templates were provided only for the files “10_basic_parameters.txt”, “11_initial_concentration.txt”, “12_hydro_climate.txt”, and “13_input_concentrations.txt” in the excel file. 
In addition to the explained input files required for a successful run of WetQual, there are some other input files which are only required if the user needs to perform a flow routing analysis for preparing hydrologic input files to WetQual. The hydrologic routing calculation in WetQual requires 3 input files: “1_basic_inputs.txt”, “2_input_time_series.txt”, and “3_bathymetry_inputs.txt”, templates of which are also available in the excel file. If evapotranspiration (ET) will be calculated by the GUI (user can provide ET data externally too), “1_ET_inputs.txt” input file is also needed. Sample of these input files are also provided in the excel file.

Note: Locations of the input files do not necessary need to be in the project folder. However, providing the input files in the project folder will reduce the chance of any potential errors.  Note that the format of all input files are “space delimited”.
