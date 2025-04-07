A signal generator is any piece of hardware that has the properties below 

* Able to set a frequency
* Able to set a power
* Turning on signal
* Turning off signal 
* A set duration of a signal

Either through native implementation or software it is also expected that a signal generator class can have the following functionality 

* Getting the current frequency 
* Getting the current power 
* Sending a list of frequencies (first index of the list will begin once frequency list is loaded) 
* Triggering to next frequency in the list 
* Returning a list of frequencies that have been loaded 

# Required Abstract Classes 
For a class to be a microwave source you have to use the abstract MicrowaveSource class as a sub class for the module. 
The base functions that need to be implemented into a microwave source are below

# Importing abstract classes 
from NV_ABJ import MicrowaveSource
class SG380(MicrowaveSource):

    @property
    def frequency_range_hz(self)->tuple[float,float]:
        """This is meant to take in the frequency range of the device as a tuple in Hz
        """
        ...
    
    @property
    def power_range_dbm(self)->tuple[float,float]:
        """This takes in the power range of the device that you are interfacing with as a tuple in dBm
        """

    def get_frequency_hz(self)->int:
        """Returns the frequency of the signal generator in Hz
        """
        ...
    @abstractmethod
    def get_power_dbm(self)->float:
        """Returns the power of the signal generator in dBm
        """
        ...

    def generate_sine_wave_hz_dbm(self,frequency:int,amplitude:float,*args,**kwargs):
        """Sets a singal frequency on the device in question in Hz

        Args:
            frequency (float): no return 
        """
        pass

    def set_power_dbm(self,power:float):
        """Sets the signal power in dBm 

        Args:
            power (float): no return
        """
        pass

    def set_frequency_hz(self,frequency_hz:int):
        """Sets the signal frequency in hz

        Args:
            frequency_hz (float): no return
        """
        pass

    def turn_on_signal(self):
        """Turns on the signal source this will map to the specific port in question
          and does not turn on the device just the signal
        """
        pass

    def turn_off_signal(self):
        """This turns off the signal source and will not turn off the device 
        """
        pass 
    
    def load_frequency_list_hz(self,frequency_list:list):
        """This is meant to be a command to load a frequency list to a device if the device can't do this it can be implemented using the set frequency
            and saving the list as a property to the class triggering you can just iterate through the list 
        """
        pass

    def get_frequency_list_hz(self)->list:
        """returns the frequency list currently loaded 
        """
        ...

    def iterate(self):
        """This will iterate through the loaded frequency list essentially setting the current frequency to the triggered values
        """
        pass
