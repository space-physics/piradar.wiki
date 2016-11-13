April 2016 testing showed that the Raspberry Pi PWM PLL could transmit useful waveforms, but some work was needed to cleanup timing glitches. 
It wasn't clear if the Raspberry Pi waveform timing glitch fix would be simple, since the issue may have been due to the non-deterministic operating system.
Conveniently, the [Red Pitaya](http://www.redpitaya.com) came to market October 2016, offering overall cheaper price than Raspberry Pi 3-based system with much better performance from Red Pitaya.


## Initial Test Proposed for Nov. 2016

A meaningful test is to confirm that we can handle streaming data to/from RF with PSK modulation.

1. [This GNURadio PSK example](https://github.com/scienceopen/piradar/blob/master/PSK_sim.grc) is set to transmit and receive a binary image of a kitten over a simulated transmitter and receiver.
2. Adding the Red Pitaya source/sink in place of the soundcard allows you to set a center transmit and receive frequency (say, 3.7 MHz).
3. Using a short hookup wire (or SMA-SMA jumper) from RX1 to TX1 of the Red Pitaya and setting transmit amplitude to 0.01 is a loopback test
4. To confirm RF is actually being used, you can connect an external oscilloscope to the wire and watch the waveform stream by.