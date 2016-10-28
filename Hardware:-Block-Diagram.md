## Block diagram

![Red Pitaya Radar block diagram](https://www.scivision.co/images/2016/pitaya-radar-block-diagram.svg)
*Red Pitaya Radar block diagram*

![Radar conceptual block diagram](https://www.scivision.co/images/2016/piradar_block.svg)
*Radar conceptual block diagram*

Receiver and transmitter use separate antennas for simplicity to start.

### RF switching
We need to avoid burning out the front end of the receiver on
transmit.
A PIN diode or mechanical relay can be used for this purpose.
Given the low power and frequent switching, a PIN diode may be the
suitable choice.

[example of PIN diode switching](https://www.arrl.org/files/file/Technology/tis/info/pdf/9101024.pdf)
 You don't need the specific filters they used, it was just an example application.

There are caveats of using PIN diodes at low frequencies, however.
Consider we may want to operate as low as 3.5 MHz.

**Power supply:** bias voltage is typically all that's needed, which is particular to the diode and is what makes the diode switch. I.e. the control voltage *is* the power supply.

### Receiver
Previous experiments used an expensive Ettus Research transceiver.
Perhaps a $20 RTL2832-based USB receiver can do the job.
[SpyVerter](http://www.rtl-sdr.com/review-of-the-spyverter-upconverter/) costs $49 and is said to be of good quality (but good enough for this project w.r.t. jitter?).
If the receiver doesn't have the frequency range you want to listen in, you can use an upconverter to get in range (e.g. filter and mixer).

**Power supply:** Depends on the exact receiver--might be over the USB connector.

### Upconverter
This may be implemented as a fixed-frequency oscillator, bandpass filter, and mixer.
Here is an [integrated RTL2832](http://www.zao.jp/radio/soft66rtl/soft66q.php) with convertor etc. for under $50 covering 3 kHz to 1.7 GHz.
You can find [several more](http://www.rtl-sdr.com/tag/upconverter/) integrated and modular frequency convertor solutions.

**Power supply:** Depends on the exact architecture.

### Transmitter
One of the first things to tackle is whether it's wiser to just use a PLL or DDS chip that can talk to any singleboard computer, perhaps using an eval kit.
Although it does seem cool to use the built-in Raspberry Pi PLL, there are also upsides to not being dependent on one piece of hardware that could change at any time.

Synthesizers choices would be along the lines of:

* [AD9834](http://www.digikey.com/catalog/en/partgroup/ad9834-ad9838/9595) $10 chip up to 75 MHz center frequency, DDS arbitrary modulation, [AD9834 eval board](http://www.analog.com/media/en/technical-documentation/user-guides/UG-266.pdf) under $100.

We will need to consider which parameters we need to modulate (amplitude, phase, frequency) with our psuedonoise waveform.

**Power supply:** Depends on exact architecture. Needs to be well filtered to avoid unintentional modulation leaking onto the transmitted waveform.

### Transmitter filter
[§ 97.307(d)](https://www.law.cornell.edu/cfr/text/47/97.307) requires spurious emissions (harmonics are typically the largest spurious emission on unfiltered transmitters) to be suppressed to 43 dB below desired emission.
This is typically accomplished via a low-pass filter.

Why do need a transmitter filter when a [typical DDS](http://www.analog.com/media/en/technical-documentation/data-sheets/AD9834.pdf) is specified at better than -50 dBc spurious emissions?

1. We may use an amplifier after the DDS that will have inherent non-linearities, creeping above -43 dBc
2. An unfiltered transmitter can create intermodulation products with other higher-frequency transmitters nearby, leaking into our own receiver (or someone else's) even when the transmitter is off.

Fixed-cutoff frequency LPFs are [available for less than $5](http://shop.qrp-labs.com/LPF).
Initially we are interested in the 7 MHz band. 
When we move to transmitting on multiple bands (say adding 3.5 MHz) we would need to electrically switch between 3.5MHz and 7MHz filters as the 7MHz filter will pass the second harmonic of the 3.5MHz signal.

For initial lab testing, we don't need this filter as long as we are not transmitting into an antenna.

It has to be a hardware filter because the DDS/PLL (or amplifier) generates the unwanted emissions in hardware due to non-ideal behavior. 
There is not a practical way to eliminate the spurious emissions in software.

**Power supply:** If a passive unswitched filter, no power supply. If a bandswitched filter, would need a modest power supply.

### Power supply
We assume there is 120 Vac utility mains power available.
There might be occasional outages so we do want to system to come back up by itself without human intervention.
Because of the deployments to northern latitudes where sunlight isn't available in winter, we aren't concerned with providing our own power for the first generation prototype.
We don't want to be a power hog however, for future situations where there might be deployments using on-site renewable energy sources (wind,solar).

### System Synchronization (Time, Frequency)
GPS 1PPS receivers are [available for $50](https://www.sparkfun.com/products/11058).
The computer clock drifts due to errors in the timebase.
These errors can be adjusted on an ongoing basis (compensating for diurnal temperature drift) by a 1PPS from a $50 GPS.

The transmitter frequency can be adjusted to remove bias in the following ways:

* monitor on-air frequency standard such as [WWV](https://www.nist.gov/time-and-frequency-services/nist-radio-stations/wwv), [CHU](http://www.nrc-cnrc.gc.ca/eng/services/time/short_wave.html) or one of many other [frequency/time reference stations](http://ac6v.com/standard.htm).
* clever method via 1PPS perhaps

**Power supply:** Typically requires a clean power supply.

#### GPSDO
if needed, GPSDO reference provides a far more accurate frequency reference.
GPSDO are available new from $175

* [Geppetto](https://www.tindie.com/products/nsayer/gps-disciplined-xcxo/)
* [BG7TBL](http://www.ebay.com/itm/171742240714)
* [Jackson Labs](http://jackson-labs.com/) (more expensive, pro grade)

### Antennas
Initially we are planning for simple transmit/receive antennas. 
Various straightforward designs have been used in a variety of HF ionospheric science efforts.

An antenna design simple enough for anyone to construct with basic hand tools is the multiband fan dipole, described in numerous sources including a [1969 SRI report](www.dtic.mil/cgi-bin/GetTRDoc?AD=AD0684938). 
The [length of this dipole will be adjusted](http://sugili.blogspot.com/2012/11/the-fan-dipole-fence-ffd-multiband.html) to account for being closer to the ground that the original design may have anticipated.

**Power Supply:** This sort of antenna requires no power source. 
Although some types of antennas, including some used in HF ionospheric science, do require power for switching or remote tuning, in interest of robustness we would initially focus on passive antenna designs.
The antenna designs that do require power come with a power injector box that simply screws inline with the existing coax cable.

## Red Pitaya Modifications
from Phil Erickson:
I have a couple hardware modifications that add something like 10 dB improvement to the receiver performance but I have had no time to test them yet.  These were tested by someone in Russia and involve adding transient suppressors and a 450 ohm to 50 ohm or 9:1 "unun" autotransformer to the input, bypassing the input opamp that is provided.  My information is that the need for this impedance transformation is exactly the same one discovered by the FlexRadio people.  Remember the Pitaya is designed as a instrumentation platform (hence the 1 MOhm impedance instead of 50 ohm for RX; you need to make sure to use a 50 ohm through terminator).

I'm about to move to doing phase noise and Allan variance calculations using our Symmetricom test set, both with the onboard oscillator and with a LVDS external oscillator locked to our site standard.  This is being done in conjunction with the HamSCI effort (see hamsci.org ) and I am in frequent contact with Pavel.  It has been quite stable so far.  I think it's a winner for anything <= 50 MHz.  Pavel is working on doing PPS synchronization but it is one of a long list of things to do in his spare time.

Finally, Pavel and I are communicating about ways to do automatic RX BPF and TX LPF switching using a glue chip and these QRP boards:

https://www.qrp-labs.com/ultimatelpf

[from Pavel]
Re: Red Pitaya sensitivity, I'd like to share my recent findings about a modification that radically improves MDS (from -106 dBm to -125 dBm) and IMD3 (from 75 dB to 122 dB).
However, this modification requires some careful micro-soldering. Without good soldering skills, there is of course a risk to damage the Red Pitaya board. So, the following modification is at your own risk.
This modification was proposed by RZ3QS. The main idea is to bypass the AD8066 opamp and to connect antenna directly to the ADC driver (LTC6403-1) via a 1:9 auto-transformer.
Some pictures of the modification and of the Red Pitaya performance after applying this modification can be found at the following links:

https://yadi.sk/i/FQv9c9ZQtiiHn    https://yadi.sk/i/5PM6GY6StmfPr   https://yadi.sk/i/lEhRdDyktmfQ3  https://yadi.sk/i/YxmCJsJ9tmfQF

There are three components to unsolder for each input, marked with crosses on the picture below. 
The cyan arrows show the possible soldering points for the 1:9 auto-transformer.

![Red Pitaya sensitivity HF sensitivity improvement](https://www.scivision.co/images/2016/pavel_coilcap.jpg)
*Red Pitaya sensitivity HF sensitivity improvement mods from Pavel*
