Before conducting a field test, it's beneficial to test the constituent parts of the radar, even using a higher frequency where it's easier to build antennas to test with targets smaller and closer than the ionosphere. 
In general the three essential functions of a radar are:

1. time synchronization: ability to send/receive with accurate absolute time--here provided by GPS.
2. transmit: ability to send a signal at a desired RF frequency and bandwidth, with accurate timing
3. receive: ability to receive a signal at a desired RF frequency and bandwidth, with accurate timing

## 1. Timing test
This test requires [Pavel Demin's radar code](https://github.com/pavel-demin/red-pitaya-notes/tree/develop/projects/radar) and to [setup an SD card for Red Pitaya](https://www.scivision.co/red-pitaya-pi-radar-setup/). Since this code is untested, it is quite likely to need some changes to fit our needs.

![PiRadar transmit timing test](https://raw.githubusercontent.com/scivision/piradar/master/doc/labtest_tx.svg)

## 2. Transmit/receive test
The antennas can be build from wooden dowels with solid wire attached. 
The dowels are about $1 each from Home Depot.
The test is run in the 38-50 MHz licence free range since this fits within the Red Pitaya maximum frequency while using shorter/smaller antennas.

![PiRadar transmit timing test](https://raw.githubusercontent.com/scivision/piradar/master/doc/labtest_rx.svg)

## 3. Monostatic radar test

### 3a. Indoor test
Can the radar detect Doppler in the lab room? Range will probably not be possible in the lab due to extreme clutter and small lab size relative to radar wavelength.

### 3b. outdoor test
Taking the radar outside, can it detect range/Doppler of people and cars/trucks? Can it detect buildings?

## Transponder

![Bent pipe radar transponder](https://raw.githubusercontent.com/scivision/piradar/master/doc/bentpipe.png)
*Bent pipe radar transponder*

This is the `xpond_red-pitaya.grc` example. 
As a first test of the transponder alone, one could simply receive the AM broadcast band and transpond it up to a frequency where you have a receiver, whether in the 40 MHz or 27 MHz or whatever you have a receiver for.
That would show that the idea of transponding works with this hardware.

The essential functions of a radar transponder are:

1. amplify incoming radar signal
2. frequency translate incoming radar signal to frequency range radar receiver is listening at

If one does not use a radar transponder, at the low frequencies the Red Pitaya is capable of transmitting/receiving at, you need large objects like buildings, aircraft and cars to get large radar returns. 
You're certainly welcome to try; you would probably start with an [FMCW homodyne radar](https://github.com/scivision/tincanradar) except using the 40 MHz band instead of 2.4 GHz like I did. 
You could also make a Doppler radar, where you deliberately don't get much range information, just Doppler (velocity) like the earliest radars.

To operate the radar in a mode more like one would use to measure the ionosphere, and with the ability for the "target" to add impairments like frequency selective fading, random phase shift, and other errors requires an active transponder. 
The only difference is that to do this you need to transmit and receive at different frequencies to avoid a feedback loop of having transmit and receive of the transponder on the same frequency.
Then when you want to operate in true ionosphere measuring mode, just set the radar receive frequency to equal the transmit frequency.