Welcome to the NV_ABJ wiki glad you're joining the userbase!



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

To use this package once you have installed it you simply need to use `from NV_ABJ import *` which by default will not import any hardware classes but will import the abstract hardware classes, units, and experimental logic. If you don't want all of this imported you can import them separately by using `import NV_ABJ` to get the package and call the path to the specific function you are interested in or import using the absolute path. This may look like `from NV_ABJ.hardware_interfaces.signal_generator.sg380.sg380 import *` which imports the signal generator class that interfaces with a SG380 made by SRS.



# Methodology

The goal of this code base is not to be the fastest but to be maintainable. This is why you'll see a lot of comments and descriptors of processes within the code. To be easily maintained python has been chosen as the primary language for this repository. There are command line interfaces (*.dll, *.exe) files but these are primarily third party files provided so we can more easily interface with equipment. If something needs to be faster try to default to C or C++ because these are more widely useable since they don't require a license such as MATLAB or Mathematica. 

# Adding Code

To add code to the data base because we want to keep it widely applicable. In the ideal case the experimental logic and analysis would not change between systems but we have different hardware so we want to make sure we follow the abstract classes guidelines when updating code. This provides a framework of expected functionality. An example of this is driving the NV using a SRS SG384 signal generator which generates a sine wave that has a frequency and an amplitude but we could reasonably also use a arbitrary wave generator(AWG) can also fulfill this requirement and experimentally we want this to be interchangeable without requiring a rewrite of the experimental logic. 

This is why the function is called `generate_sine_wave_hz_dbm()` because it can be done by both the signal generator needs a frequency and power level but the AWG needs a duration as well so we code the signal generator class to take in all additional terms but not to use them. This means we don't change experimental logic and we can have transference of the code. 

This is very difficult to do correctly on the first go which is why it is asked that you create a branch from the main branch when you start editing code. This can then be merged to the main branch after thorough consideration so we can avoid breaking others working experiments. We also want to iterate the version number located in the `pyproject.toml` file on every merge this will allow systems that want to update to update and revert to an earlier version more quickly if problems arise. 
 

