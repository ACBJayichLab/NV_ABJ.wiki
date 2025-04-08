# Use Cases 
This hardware implementation complies with the abstract definitions for a microwave source. It should be functionally compatible for models SG382, SG384, and SG386 however, only the SG384 has been tested so far.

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

# All Available Commands 
