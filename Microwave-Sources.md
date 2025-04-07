A microwave source in this case is most closely linked to anything that we use to supply RF to the nitrogen vacancy. This may mean that other microwave sources don't fall into this abstract class it may also mean that more than one item makes the microwave source. For example, we consider the microwave source in most experiments to be the SG384 but in this use case we really should consider the microwave source to be the SG384 and the microwave switch. This is because the microwave switch adds the functionality of duration control which is essential for driving the nitrogen vacancy correctly. The microwave switch is also not necessary for experiments using triggered arbitrary wave generators but these devices fulfill the same roll so the class needs to specify the necessary components for the devices in use. 

# Required Abstract Functionality
For a class to be a microwave source you have to use the abstract `MicrowaveSource` class as a sub class for the module. By importing this abstract class as a subclass you will not be able to create a microwave source without the required functions defined. This doesn't assure the correctness of the code but it does encourage compatibility.

    from NV_ABJ import MicrowaveSource
    class SG380(MicrowaveSource):

##  frequency_range_hz
This is meant to return the frequency range of the device as a tuple in Hz. It may be something that is defined by the code and not interfaced from the device or it could be something that is pulled from the device when a new class is instantiated. It is a property function because this is not something that necessarily needs regular updating or computation it should be static through the duration of the class. 
        
    @property
    def frequency_range_hz(self)->tuple[float,float]:

## power_range_dbm
    
    @property
    def power_range_dbm(self)->tuple[float,float]:
        """This takes in the power range of the device that you are interfacing with as a tuple in dBm
        """

## get_frequency_hz

    def get_frequency_hz(self)->int:
        """Returns the frequency of the signal generator in Hz
        """
        ...
## get_power_dbm

    def get_power_dbm(self)->float:
        """Returns the power of the signal generator in dBm
        """
        ...

## generate_sine_wave_hz_dbm

    def generate_sine_wave_hz_dbm(self,frequency:int,amplitude:float,*args,**kwargs):
        """Sets a singal frequency on the device in question in Hz

        Args:
            frequency (float): no return 
        """
        pass

## set_power_dbm

    def set_power_dbm(self,power:float):
        """Sets the signal power in dBm 

        Args:
            power (float): no return
        """
        pass

## set_frequency_hz

    def set_frequency_hz(self,frequency_hz:int):
        """Sets the signal frequency in hz

        Args:
            frequency_hz (float): no return
        """
        pass

## turn_on_signal

    def turn_on_signal(self):
        """Turns on the signal source this will map to the specific port in question
          and does not turn on the device just the signal
        """
        pass

## turn_off_signal

    def turn_off_signal(self):
        """This turns off the signal source and will not turn off the device 
        """
        pass 

## load_frequency_list_hz
    
    def load_frequency_list_hz(self,frequency_list:list):
        """This is meant to be a command to load a frequency list to a device if the device can't do this it can be implemented using the set frequency
            and saving the list as a property to the class triggering you can just iterate through the list 
        """
        pass
## get_frequency_list_hz

    def get_frequency_list_hz(self)->list:
        """returns the frequency list currently loaded 
        """
        ...

## iterate
    def iterate(self):
        """This will iterate through the loaded frequency list essentially setting the current frequency to the triggered values
        """
        pass
