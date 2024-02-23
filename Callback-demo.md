### rubberdaq_test_mock_dlh
This test application demonstrates the data movement between a producer and consumer (LatencyBuffer inserter) entity in the Readout subsystem. The two path can be enabled with either `--cb` for callbacks and `--ct` for threads.
Default values are set to simulate WIBEthernetTypeAdapter data streams.

```
rubberdaq_mock_dlh
Usage: rubberdaq_test_mock_dlh [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  -n INT                      Number of data streams in the test.
  --rate FLOAT                Rate of data producers. [kHz]
  --lb_numa_node INT          NUMA node for LBs to allocate on.
  -c UINT                     Capacity/size of latency buffer.
  --run_secs INT              How many seconds the test should run.
  --ct                        Consumer threads mode.
  --cb                        Consume callback mode.
```

To run the app with threads for 60 seconds with 10 producer streams, you can do:
```
taskset -c 0-15,32-47 rubberdaq_test_mock_dlh --run_secs 60 -n 10 --ct
```

To run the app with callbacks for 60 seconds with 10 producer streams, you can do:
```
taskset -c 0-15,32-47 rubberdaq_test_mock_dlh --run_secs 60 -n 10 --cb
```

Taskset is used to lock-on a dedicated NUMA node, as we don't have control on the IOManager based intermediate buffers' memory allocation.