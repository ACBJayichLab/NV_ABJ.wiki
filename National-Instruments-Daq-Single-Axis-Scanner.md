# Importing 
`from NV_ABJ.hardware_interfaces.scanner.ni_daq_scanner.ni_daq_scanner import *`

# Code Examples
There are two types of scanners that are intended to be attached to this. One where we monitor the voltage with a reading channel and another where we assume the voltage is reached and the desired location is set. This would be the difference between using an FSM and a piezo electric positioner. The FSM we simply assume reaches the end position but the positioner we would like to monitor.

    conversion_volts_per_meter_setting:float
    conversion_volts_per_meter_getting:float = None

    device_name_output:str
    channel_name_output:str
    device_name_input:str = None
    channel_name_input:str = None

    # Limits on the device if we want to set them
    position_limits_m:tuple = (None,None) # This is based on the scanner if it has a limit of 3um or a voltage limit it will throw an error if it is exceeded 

    #This is the configuration for the stabilization of the scanner 
    timeout_waiting_for_voltage_set_s:int = 10
    stability_voltage_difference:float = 0.004
    voltage_sample_rate:int=1000
    samples_per_read:int=100