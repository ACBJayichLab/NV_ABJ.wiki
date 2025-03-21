A signal generator is any piece of hardware that has the properties below 

* Able to set a frequency
* Able to set a power
* Turning on signal
* Turning off signal 

Either through native implementation or software it is also expected that a signal generator class can have the following functionality 

* Getting the current frequency 
* Getting the current power 
* Sending a list of frequencies (first index of the list will begin once frequency list is loaded) 
* Triggering to next frequency in the list 
* Returning a list of frequencies that have been loaded 

Utilizing the signal generator can be done as follows where the SG380 series made by SRS can be passed to the interface and called abstracting the hardware away from the logic
    from NV_ABJ import SignalGeneratorInterface,SG380,ConfigurationSG380

    import numpy as np
    frequency_list = np.arange(10_000_000,20_000_000,1_000_000)

    signal_generator_configuration = ConfigurationSG380(gpib_address = 'GPIB0::27::INSTR')
    signal_generator_hardware = SG380

    with SignalGeneratorInterface(signal_generator_configuration,signal_generator_hardware) as sg:
        sg.turn_on_signal() # Turns on signal generation
        print(sg.frequency_range_hz) # Returns the signal generators frequency range in Hz
        print(sg.power_range_dbm) # Returns the signal generators power range in dBm
        sg.set_frequency_hz(11_111_111) # Sets the signal generators frequency in Hz
        sg.set_power_dbm(-62.5) # Sets the signal generators power in dBm
        print(sg.get_frequency_hz()) # Gets the current frequency of the signal generator 
        print(sg.get_power_dbm()) # Gets the current power of the signal generator 
        sg.load_frequency_list_hz(frequency_list) # Loads a list of frequencies to the signal generator 
        print(sg.get_frequency_list_hz()) # Returns the list of frequencies loaded into the signal generator 
        sg.iterate_frequency() # Iterates to operating the next frequency in the list 

If desired you can also handle the opening and closing manually with the `make_connection()` and the `close_connection()` commands 


    sg = SignalGeneratorInterface(signal_generator_configuration,signal_generator_hardware)
    # Opens the connection
    sg.make_connection()

    sg.turn_on_signal() # Turns on signal generation
    print(sg.frequency_range_hz) # Returns the signal generators frequency range in Hz
    print(sg.power_range_dbm) # Returns the signal generators power range in dBm
    sg.set_frequency_hz(11_111_111) # Sets the signal generators frequency in Hz
    sg.set_power_dbm(-62.5) # Sets the signal generators power in dBm
    print(sg.get_frequency_hz()) # Gets the current frequency of the signal generator 
    print(sg.get_power_dbm()) # Gets the current power of the signal generator 
    sg.load_frequency_list_hz(frequency_list) # Loads a list of frequencies to the signal generator 
    print(sg.get_frequency_list_hz()) # Returns the list of frequencies loaded into the signal generator 
    sg.iterate_frequency() # Iterates to operating the next frequency in the list 

    # Closes the connection
    sg.close_connection()