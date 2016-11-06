
processor | receiver | transmitter | subtotal cost
----------|----------|-------------|--------------
[Red Pitaya](http://www.redpitaya.com) | dual,onboard | dual,onboard | $166
Rpi 3     | RTL2382+ 2x upconverter | [AD9834 DDS](http://www.analog.com/media/en/technical-documentation/data-sheets/AD9834.pdf) + MPU | 35 + 2*50 + (10+40) = $185
Rpi 3     | Ettus B200 | (same B200) | 35 + 715 + 0 = $750
NUC / i5  | RTL2382 + 2x upconverter | HackRF One | 520 + 2*50 + 324 = $944
NUC / i5  | Ettus B200 | (same B200)   |   520 + 715 + 0 = $1235 

module | description | subtotal cost
-------|-------------|--------------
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

## Example Configurations
A question with using Rpi or Beaglebone with SDR is does it have enough CPU to do a loopback test?

[Project for Raspberry Pi running HackRF](https://github.com/crescentvenus/WALB) -- but could an Rpi3 run 2 HackRFs simultaneously or one HackRF and one RTL2832 simultaneously?

[Descripton of BeagleBone Black with Ettus B200](https://discourse.criticalengineering.org/t/howto-gsm-base-station-with-the-beaglebone-black-debian-gnu-linux-and-a-usrp/56)  -- the Raspberry Pi 2 and 3 both generally have a lot more CPU power than the BBB. But there are some places w.r.t. I/O that the BBB still wins. Not sure if they apply here.