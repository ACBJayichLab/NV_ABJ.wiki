Welcome to the NV_ABJ wiki glad you're joining!



# Installation 

To install this repository make sure to install python on the system. It is recommend to use 3.12 or newer as this is what a majority of the base code was programmed in. There are also quirks to the system that are present solely due to using windows as the base operating system. Feel free to try older versions of python or different OS but the majority of experiments are run with windows at this time so the target OS is windows. 

It is also recommended to use a python package manager such as [Anaconda](https://www.anaconda.com/download/success) this will allow you to maintain different python environments if needed and make updating packages and python a little easier. 

1. Download the repository either by using a git client allowing you to update periodically or as a zip file
2. Open the python file labeled `nv_abj_installer.py`. This will create a temporary folder in your computer and install the files into your Python pip library. 
 > This is a python package if you wish to install the package in a different way the core functionality is located in the `NV_ABJ` folder
3. Install any additional programs needed for your experimental apparatus pip installs and also third party command line interfaces 

## Third Party warning 
Be aware some of the applications of this code requires a third party command line interface. The practical affect is if you are running one of the following scripts for your hardware you need to add certain folders to your environment variables. Depending on your coding ide you may need to restart the computer to have the added environment variables paths take affect. To test your commands you will have to open a new command prompt after setting the variable. [Adding environment variables on windows 10](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/)

* SpbiclPulseBlaster, You must link to the spin core folder containing `spbicl.exe` usually located at `C:\SpinCore\SpinAPI\interpreter`. You can test this works by typing in `spbicl` into your command prompt and checking windows recognizes the command. Installed from [Spin Core](https://www.spincore.com/support/spinapi/)
* CacliJpe - You must link to the folder containing `cacli.exe` and the associated `*.dll` file usually `JpeCpscLIDLL.dll` but it depends on your version. Use `cacli /USB` to list the attached devices and check the commands work. Install the correct version from [JPE Cryogenics](https://www.jpe-innovations.com/cryo-uhv-products/cryo-positioning-systems-controller/)

# Using the Package 

To use this package once you have installed it you simply need to use `from NV_ABJ import *` which by default will not import any hardware classes but will import the abstract hardware classes, units, and experimental logic. If you don't want all of this imported you can import them separately by using `import NV_ABJ` to get the package and call the path to the specific function you are interested in or import using the absolute path. This may look like `from NV_ABJ.hardware_interfaces.microwave_sources.sg380.sg380 import *` which imports the signal generator class that interfaces with a SG380 made by SRS.

# Creating an Experimental Configuration Module 

# Updating the Modules 

# Using/Making a GUI