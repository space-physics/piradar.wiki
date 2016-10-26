A forward model is how we choose to represent the physical world in the simulation space and ultimately in the data inversion algorithm.

## Ionosphere
We started off using [IRI and Appleton disperson](https://github.com/scienceopen/pyiri90) as a first look at reflectivity of the ionosphere as a function of (time,location,altitude,frequency,solar conditions). 
This is a climatological model capturing median slow time behavior.

Initially we use the Rayleigh fading model as a first pass at fast-time channel impairments. Better models will be incorporated as the project progresses

## Ground clutter
Because an NVIS antenna is low to the ground, the majority of the energy is directed skyward. 
A [Canadian military report](http://www.dtic.mil/dtic/tr/fulltext/u2/a359266.pdf) has examples of range-doppler plots with ionospheric returns mixed with clutter. 
Their goal was actually to detect objects on the surface using ground waves, and we are using different waveforms, so our radar signal environment is different.

## Radar waveform
Juha has sent along code for this previously, a pseudorandom phase modulated signal.
Looks like there are functions for generating arbitrary continous waveforms, and acquiring on trigger:

http://libdoc.redpitaya.com/rp_8h.html

There is also a sdr fpga image developed by Pavel Demin. 
It has all of components we need, a DDC and DUC, on two channels. 

The software by default connects to an external computer, so that HAM radio people can use their windows software. 
However, one could modify the TCP server and build a native red pitaya library to generate waveforms and to record downconverted data. 
Adding triggering would require some fpga engineering. 

https://github.com/pavel-demin/red-pitaya-notes/blob/master/projects/sdr_transceiver/server/sdr-transceiver.c


http://pavel-demin.github.io/red-pitaya-notes/sdr-transceiver-hpsdr/
makes a very clean 6 dBm signal out with 85 dBc or better noise close in according to our FieldFox.  

## Modulation choice
[FDMA](https://en.wikipedia.org/wiki/Frequency-division_multiple_access) is not practical as a measurement technique, since HF is so jam-packed with signals. 
[TDMA](https://en.wikipedia.org/wiki/Time_division_multiple_access) is also not suitable by itself as the HF transmissions are usually constant or very frequent and unpredictable.
![HF spectrogram](https://www.scivision.co/images/2016/HFspectrum.jpg)
*HF Spectrum from 1..11 MHz by Alexandru Csete*

This leaves [CDMA](https://en.wikipedia.org/wiki/Code_division_multiple_access), the method employed by this system. 
Unsynchronized transmissions appear as noise to other stations and non-CDMA users.
We could synchronize our transmissions as well if there is an advantage for our specific purposes that justify it, but for now we use unsynchronized CDMA.
Given the CPU processing constraints, TDMA with CDMA might be used (each station takes a turn to transmit).
CDMA also protects us from narrowband powerful transmitters that may be as much as 100 million times stronger than our transmitter.