A signal generator is any piece of hardware that has the properties below 

* Able to set a frequency
* Able to set a power

Either through native implementation or software it is also expected that a signal generator class can have the following functionality 

* Getting the current frequency 
* Getting the current power 
* Sending a list of frequencies (first index of the list will begin once frequency is loaded) 
* Triggering to next frequency in the list 
* Returning a list of frequencies 

Utilizing the signal generator can be done as follows where the SG380 series made by SRS can be passed to the interface and called abstracting the hardware away from the logic 

`from NV_ABJ import SignalGeneratorInterface,SG380,ConfigurationSG380`

`import numpy as np`
`frequency_list = np.arange(10_000_000,20_000_000,1_000_000)`

`srs_cfg = ConfigurationSG380(gpib_address = 'GPIB0::27::INSTR')`

`signal_generator_configuration = srs_cfg`
`signal_generator_hardware = SG380`


`with SignalGeneratorInterface(signal_generator_configuration,signal_generator_hardware) as sg:`
    `sg.turn_on_signal()`
    `print(sg.frequency_range_hz)`
    `print(sg.power_range_dbm)`
    `sg.set_frequency_hz(11_111_111)`
    `sg.set_power_dbm(-62.5)`
    `print(sg.get_frequency_hz())`
    `print(sg.get_power_dbm())`
    `sg.load_frequency_list_hz(frequency_list)`
    `print(sg.get_frequency_list_hz())`

    `sg.load_frequency_list_hz(frequency_list)`
    `print(sg.get_frequency_hz())`
    `sg.iterate_frequency()`
    `print(sg.get_frequency_hz())`