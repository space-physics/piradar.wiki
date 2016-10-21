[Python Raspberry Pi radar transmit code](https://github.com/scienceopen/piradar)
This is a very basic test to see what the CPU could handle--generating and transmitting a live RF waveform.
Juha did additional testing and found timing glitches that could be due to the non-deterministic Debian OS.

Consider potential difficulties associated with forward coding to work around timing glitches.

[rpitx code](https://github.com/F5OEO/rpitx) is capable of IQ modulation (amplitude and phase modulation real & imaginary), via PWM.
Even if we don't use the Rpi PLL, maybe [this code](https://github.com/F5OEO/rpitx/blob/master/src/RpiTx.c) provides clues as to IQ modulation via PWM.

* Is phase modulation alone enough?

<figure>
<img src="https://www.scivision.co/images/2016/piradar_pm.png" alt="phase modulation spectrum for Raspberry Pi radar">
<figcaption>Example of 10 kHz bandwidth phase modulation spectrum for Raspberry Pi PLL, sample rate 100 kHz</figcaption>
</figure>

### examples of various Raspberry Pi radio transmit

[example setup and code](/raspberry-pi-onboard-radio-iq-transmit-capabilities/)

### cloud and fog computing
We want data to be relayed to the Internet and a cloud server for archival purposes and friendly presenation of data.
For our project, I think just getting to the point where the internet-connected nodes shove data into a cloud server, even via SFTP if time runs short is fine.


#### network dataflow
Given the limited data bandwidth of internode communications ~ 10kbit/s, we will need to do fog computing--preprocess data at the nodes themselves.
If we suppose the receiver operates at 100 kS/s and 16 bit/S, we have a 1.6 Mbit/s stream -- far too much to relay across an intermittant HF over the horizon data link.

Suppose we process that down to (quantity / range cell), say there are 50 range cells to each of 8 neighbor nodes, and each measurement quantity is a 32-bit float.
Assuming no time averaging, that would yield 8 * 50 * 32 = 12.8 kbit/s.
OK, so that's getting close to feasible.
We do have to account for RF channel overhead like FEC, but suppose the data is compressible by a factor of 2:1 (or that we time average by a factor of N=2).
Voilà, now we have a manageable dataflow.

Oops, we need to consider there may be extended duration comms outages during major solar storms (which is exactly the time that measurements are most precious).
We will have to cache processed results for as much as 3 days due to diurnal variations and solar storms.

#### Data storage
Some sort of on-site archival storage seems inevitable.
We may later realize there is better processing that can be done, or for some fantastic event we just want all the data we can get.
In Oct 2016, a 200 GB micro SD card is $70.
Assuming 200 kByte/s, we can store about 11 days of raw data at 100 kHz bandwidth.
Hmm, that's a little short on storage time.
I think the radar system will have a relatively high duty cycle, so I'm not sure we want to cut back on observations.
More likely, we will consider discarding data from uninteresting times.
Michael Hirsch has exactly this problem for his high speed PhD camera system, where each camera collects over 1TB/day, and only 1% of it is interesting.
Consider SD card write cycle lifetime (Michael uses mechanical HDD for his work).
Let's assume 1000 complete writes for simplicity.
That's an 11*1000/365 ~ 30 year SD card lifetime.
So a potential CONOPS is to write all data to SD card and delete uninteresting times automatically.
