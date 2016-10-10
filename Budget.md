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

Here are a few choices for #4-#6 vs. cost

processor | receiver | transmitter | subtotal cost
----------|----------|-------------|--------------
Rpi 3     | RTL2382+upconverter | BCM2835 on-CPU PLL | 35+50+0 = $85
NUC / i5  | RTL2382+upconverter | HackRF One | 520 + 50 + 324 = $894
NUC / i5  | HackRF One | HackRF One  |   520 + 324 + 324 = $1168

[Project for Raspberry Pi running HackRF](https://github.com/crescentvenus/WALB) -- but could an Rpi3 run 2 HackRFs simultaneously or one HackRF and one RTL2832 simultaneously?