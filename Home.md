## Background on aeronomy radars
We propose a dense network of dual-mission HF radars costing 95% less than contemporary radar nodes.
Our nodes simultaneously probe the ionosphere and relay data.
Each radar node will cost $200 for standard resolution/bandwidth nodes and $400 for high resolution/bandwidth nodes.
This is a price point that citizen scientists and primary school science classes can build and deploy.
The radar nodes work together as an infrastructure-less self-organizing network, transmitting pseudonoise waveforms hundreds of kilometers in the shortwave radio bands.
The waveforms simultaneously measure atmospheric characteristics and contain data relayed through the mesh to other nodes or to internet destinations. 

Each radar node contributes to:

* improving ionospheric models via measurements as an alternate or complement to GNSS TEC measurements
* 4-D imaging of the Earth’s atmosphere/ionosphere
* data relay from isolated sites (e.g. flood alarm, tracking animals)
* Solar storm impact detection and quantification

## Prior work
[Hysell, Milla, Vierinen "A multistatic HF beacon network for ionospheric specification in the Peruvian sector"](http://onlinelibrary.wiley.com/doi/10.1002/2016RS005951/epdf) describes a 3-site system comprised of one dual-frequency transmitter using similar coding at 1/2 Watt, and two receiver sites, all synchronized via GPS.
One of the key factors noted in the work was the immense oversampling of the received signal, implying that a much more modest SDR might be used.


![HF radar echogram](https://www.scivision.co/images/2016/piradar_hysell_echogram.png)
*HF Radar echogram from JGR 2016 [A multistatic HF beacon network for ionospheric specification in the Peruvian sector](http://onlinelibrary.wiley.com/doi/10.1002/2016RS005951/abstract)*

## PiRadar Project Description
Initial experiments show that the CPU & PLL on the Raspberry Pi 3 may be capable of [transmitting](https://github.com/ha7ilm/rpitx-app-note) HF radar waveforms with sufficient spatial resolution to resolve interesting atmospheric disturbances.
Implicit in that is the ability for the Raspberry Pi 3 to transmit medium-bandwidth data over HF.

The open-source radar system will be documented and described sufficient for a “Hackaday” type article enabling citizen scientists and school teachers to build and deploy their own.

## Competing/Complementary systems
The PiRadar system has two primary functions

1. data transceiver-long range (> 100 km) broadband HF data. One-way or two-way to end nodes, mesh relay in the middle.
2. ionospheric radar-probe with range resolution of 1-25km depending on PiRadar model.


## References
[PLL modulation](http://cp.literature.agilent.com/litweb/pdf/ads15/dgpll/dgpll023.html)

[math of PLL modulation](http://www.aicdesign.org/2003%20PLL%20Slides/L070-Mod&Demod-2UP(9_1_03).pdf)

[Fundamentals of DDS (9 pages)](http://www.analog.com/media/en/training-seminars/tutorials/MT-085.pdf)

[DDS waveform generation (we might be interested in Figure 6 operation)](http://www.analog.com/library/analogdialogue/archives/46-01/DDS_devices.html)

[DDS app note](http://www.thinksrs.com/downloads/PDFs/ApplicationNotes/DDS.pdf)
