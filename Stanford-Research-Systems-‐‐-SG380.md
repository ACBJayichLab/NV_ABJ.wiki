# Compatible Equipment 
This hardware implementation complies with the abstract definitions for a microwave source. It should be functionally compatible for models SG382, SG384, and SG386 however, only the SG384 has been tested so far.

> [!CAUTION]
> The functionality of this class assumes a microwave switch is present before the microwaves are able to be delivered to the sample in question. Because of this when you turn on the signal to the SG380 series it will directly turn on the signal there is no priming that will occur. This means when utilizing this class for experimental logic it is assumed the SG380 series is connected to a microwave switch to control duration


# Importing 
         from NV_ABJ.hardware_interfaces.microwave_sources.sg380.sg380 import *

# Configuring The Source 

There are two channels possible to use on the SG380 series either the BNC for lower frequency or N-Type ports for higher frequency signals.

**The default for the channel is N-Type** if you would like to change that or explicitly define it you can import SG380Channels from the same folder location.

      microwave_source = SG380(gpib_address = "GPIB0::27::INSTR",
                               channel = SG380Channels.n_type)

The GPIB address above should be replaced with the address you are using for your signal generator it is a string. This module uses `pyvisa` so if you can interface using `pyvisa` that will sufficiently work for the class.

For the channel, you can define it as SG380Channels.n_type or SG380Channels.bnc to select the N-Type or BNC respectively.

# Using the SG380 as a Microwave Source
Because this is a connected device you have the option to use a context manager which is recommend. This generally will appear as below.

      with microwave_source:
           microwave_source.set_frequency_hz(2.87e9)
           microwave_source.set_power_dbm(-15)
           microwave_source.turn_signal_on()
           # Your experimental code here 

This should be noted that you can achieve the same functionality using the below 
> [!IMPORTANT]
> If you are designing a experimental logic that will be applied to multiple systems it is recommend to use the function `generate_sine_wave_hz_dbm` to allow for loading the function with non-relevant keywords that are necessary for other microwave sources.
     
      with microwave_source:
           microwave_source.generate_sine_wave_hz_dbm(frequency_hz = 2.87e9, power_dbm = -15)
           microwave_source.turn_signal_on()
           # Your experimental code here 

This may appear a bit more clunky but if you're writing experimental logic this will be a better fit allowing us to define additional key words that are used by different instruments like an AWG may need the keyword "duration_s" to tell the function how long specifically to set the frequency for because a microwave switch is not needed for the implementation. 

You may also interface the SG380 without a context manager. You may want to do this to circumvent the context manager turning off the signal on close. this is to make sure when we are running an experimental code the microwave source turns off reliably to avoid any issues of thermal heating or damaging the sample. 
> [!WARNING]
> Because of this the following method does not provide the error handling of the context manager we want to avoid this use for experimental logic applications

    microwave_source.make_connection()
    microwave_source.generate_sine_wave_hz_dbm(frequency_hz = 2.87e9, power_dbm = -15)
    microwave_source.turn_signal_on()
    # Your experimental code here
    microwave_source.close_connection() 

# All Available Commands 
