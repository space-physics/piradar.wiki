## PiRadar Project Description
The initial testing showed the Raspberry Pi PWM PLL could transmit useful waveforms, but some work was needed to cleanup timing glitches. 
Conveniently, the [Red Pitaya](http://www.redpitaya.com) came to market Fall 2016, offering overall cheaper price than Raspberry Pi 3-based system with much better performance from Red Pitaya.


## measured performance of concept test
Initial experiments show that the CPU & PLL on the Raspberry Pi 3 may be capable of [transmitting](https://github.com/ha7ilm/rpitx-app-note) HF radar waveforms with sufficient spatial resolution to resolve interesting atmospheric disturbances.
Implicit in that is the ability for the Raspberry Pi 3 to transmit broadband data over the horizon on HF using the ionosphere as a giant natural mirror 200 km in altitude.

Initial testing showed 20 ms jitter on transmit waveforms with Raspberry Pi PLL--need to reduce this by at least one order of magnitude to get useful radar resolution.

[GPIO latency issues](https://github.com/raspberrypi/firmware/issues/516)

Command used to test jitter.
We tweaked the Raspberry Pi's `/boot/config.txt` as per link above to help jitter.

    sudo rpitx -i tx_code-l10-b100-000000.bin -f 50000 -s 100000 -l -m IQFLOAT -p -53

Jitter was measured with a USRP N-series locked to GPS.
I believe we can borrow an equivalent system to measure jitter, as it would otherwise cost a couple thousand dollars for this reference equipment.
In the meantime, we can simply use a cheap receiver--if we don't see jitter, there must be little jitter.
If we see jitter, then we can use the expensive setup to see what the jitter source is (TX or RX).

For loading/decoding the waveform you can use the standard filesink in `gnuradio`.
You can also use the [digital_rf filesink](https://github.com/ryanvolz/digital_rf).

Much geoscience radar community radar processing is nowadays done using `digital_rf`, so that should probably be the format to aim for in digitizing raw voltage data.
It shouldn't be too difficult to create digital_rf from a rtl_sdr dongle instead of the USRP.


We generate a repeating pseurandom binary phase modulated waveform, 1000 bits and 100 microsecond baud length

We test in lab doing an RF loop back.
Send a short coded sequence and record that.

Juha's initial look seems to show frequencies are stable on the long term.
They are approximately as accurate as the quartz crystal on the Raspberry Pi.
The timing of phase code edges has a 20 microsecond / 1 ms timing error standard deviation, which is probably related with granularity of timing in software.

