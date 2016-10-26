## Bibliography
[PLL modulation](http://cp.literature.agilent.com/litweb/pdf/ads15/dgpll/dgpll023.html)

[math of PLL modulation](http://www.aicdesign.org/2003%20PLL%20Slides/L070-Mod&Demod-2UP(9_1_03).pdf)

[Fundamentals of DDS (9 pages)](http://www.analog.com/media/en/training-seminars/tutorials/MT-085.pdf)

[DDS waveform generation (we might be interested in Figure 6 operation)](http://www.analog.com/library/analogdialogue/archives/46-01/DDS_devices.html)

[DDS app note](http://www.thinksrs.com/downloads/PDFs/ApplicationNotes/DDS.pdf)


## Competing system technology 

### HF long-range infrastructure-less data transceivers

* [ALE](https://en.wikipedia.org/wiki/Automatic_link_establishment) (Automatic Link Establishment)
* [Winlink](http://www.philsherrod.com/Winlink/Radio_Only_Winlink.pdf)

The problems these systems have in common for our experiments and deployments include]

1. too expensive radios ~$1000 ham radio transceivers
2. too little instantaneous bandwidth: < 3.5 kHz typically.

These systems fail to use [Shannon-Hartley theorem](https://en.wikipedia.org/wiki/Shannon%E2%80%93Hartley_theorem) optimally.
One can trade bandwidth and/or time for power<-->SNR.
In essence we are proposing a more optimal use of scarce RF resources by using low-power pseudonoise broadband waveforms that other users will scarcely detect.


## Other crowd-sourced radio science projects
Numerous other crowd-sourced radio science projects out there, including:

* [Radio Jove](http://www.radiojove.org/SUG/) 20 MHz receiver network
listening to Jupiter's decametric radiation. Seems to use spectrum vs.
time.
* [Aurorasaurus](http://aurorasaurus.org) actually for optical
measurements, but has great citizen use and visualization.


