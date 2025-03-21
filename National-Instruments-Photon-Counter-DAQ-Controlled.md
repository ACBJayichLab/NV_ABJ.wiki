# Code Examples 

To implement a counter class you simply need to supply the name of the device, the counter port, and the trigger port

    device_name = "PXI1Slot4"
    counter_pfi = "pfi0"
    trigger_pfi = "pfi2"

    
    photon_counter = NationalInstrumentsPhotonCounterDaqControlled(device_name=device_name,
                                   counter_pfi=counter_pfi,
                                   trigger_pfi=trigger_pfi)

To get the counts of a singular count for a dwell time you can call get_counts_raw function 

    counts = photon_counter.get_counts_raw(dwell_time_nano_seconds=150)

To get per seconds just call get_counts_per_second 

    counts_per_sec = photon_counter.get_counts_per_second(dwell_time_nano_seconds=150)

If you are running a repeated triggered event such as with a sequence that's repeated like we traditionally get_counts_raw_when_triggered

    counts = photon_counter.get_counts_raw_when_triggered(dwell_time_nano_seconds=150,number_of_data_taking_cycles=10)

If you want to return per second on the trigger 

    counts_per_sec = photon_counter.get_counts_per_second_when_triggered(dwell_time_nano_seconds=150,number_of_data_taking_cycles=10)


# Photon Counter Physical Implementation

# Fundamental Limitations
The national instruments photon counter has a fundamental limit associated with the daq clock. This can be visualized below where we see a stepping function. The Clock that is input into the daq is a 20MHz signal from the SRS and we can see that the counts increase by one roughly every clock cycle. 

For the NI PXIe-6361 this corresponds to a counting limit of 25M Samples per second and a minimum dwell time of 150ns with 25ns bin spacing

![ni_daq_dwell_time](https://github.com/user-attachments/assets/6a88f0a7-cb04-4cf9-a2e8-42f69b9fb623)

If you would like to make a similar plot to test your daq you can use a similar code snippet as below. It creates a photon counter and increments it every 5ns from 150ns to 600ns



    device_name = "PXI1Slot4"
    trigger_pfi = "pfi2"
    counter_pfi = "pfi0"
    ctr = "ctr0"
    port = "port0"

    
    photon_counter = NationalInstrumentsPhotonCounter(device_name=device_name,
                                   counter_pfi=counter_pfi,
                                   trigger_pfi=trigger_pfi)

    nano_seconds_array = np.arange(200,600,5)
    dwell_counts_averages = np.zeros(len(nano_seconds_array))


    for index,dwell_time in enumerate(nano_seconds_array):
        counts_list = np.zeros(100)
        for i,v in enumerate(counts_list):
            counts = photon_counter.get_counts_raw(dwell_time_nano_seconds=dwell_time)
            counts_list[i] = counts

        dwell_counts_averages[index] = np.mean(counts_list)

    import matplotlib.pyplot as plt
    print(nano_seconds_array,dwell_counts_averages)
    plt.scatter(nano_seconds_array,dwell_counts_averages)
    plt.xlabel("Time Duration (ns)")
    plt.ylabel("Average Counts")
    plt.title("Average Counts per Dwell Time")
    plt.show()

