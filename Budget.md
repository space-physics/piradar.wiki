
module | description | subtotal cost
----------|-----------|--------------
[Red Pitaya](http://www.redpitaya.com) | dual TX/RX Zynq FPGA/dual-core CPU | $166
[GPS 1 PPS](https://www.adafruit.com/product/746) | Provides absolute time ~ 100 ns in TTL pulse | $40


The ionospheric radar or data transceiver can be broken down into six components:

1. antenna: suitable for NVIS. For this list, we include impedance matching with antenna.
2. TX/RX/loopback switching
3. GPS: provides 1PPS for time sync, optional 10MHz for highly precise frequency
4. transmitter
5. receiver
6. computer: sufficient to handle live datastream, post-processing, and caching/storage 

We assume that items #1, #2 and #3 are common to most radar hardware choices.

 #4 and #5 are driven by RF instantaneous bandwidth. 
Many commercial SDRs are rightfully designed for >> 10 MHz instantaneous bandwidth (driven by need to work directly as a cellular, Bluetooth, Wifi or high resolution radar transceiver). 
In distinction, we need << 1 MHz instantaneous bandwidth to avoid every participant needing an experimental license. Current regulatory structures may make using more than about 10 kHz instantaneous bandwidth on a widespread basis more challenging. 

The table above shows a few choices for #4-#6 vs. cost.

This table didn't include filter pricing, since filters will cost less than these parts and will be common to all topologies. GPS is also not included here since it's common to all architectures.
