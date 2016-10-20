
## Background on aeronomy radars
Remote sensing of the upper atmosphere of earth has historically included giant radars costing $100M (e.g. Arecibo).
We propose an inexpensive radar network costing less than $200 per node that citizen scientists and primary school science classes can build and deploy.
The radar nodes work together as an infrastructure-less self-organizing network, transmitting pseudonoise waveforms hundreds of kilometers in the shortwave radio bands.
The waveforms simultaneously measure atmospheric characteristics and contain data relayed to the cloud for offline processing for purposes including:

* improving ionospheric models vis measurements as an alternate or complement to GNSS TEC measurements
* 4-D imaging of the Earth’s atmosphere/ionosphere
* data relay from isolated sites (e.g. flood alarm, tracking animals)
* Solar storm impact detection and quantification

## Prior work
[Hysell, Mill, Vierinen](http://onlinelibrary.wiley.com/doi/10.1002/2016RS005951/epdf) "A multistatic HF beacon network for ionospheric specification in the Peruvian sector" describes a 3-site system comprised of one dual-frequency transmitter using similar coding at 1/2 Watt, and two receiver sites, all synchronized via GPS.
One of the key factors noted in the work was the immense oversampling of the received signal. 


![HF radar echogram](https://www.scivision.co/images/2016/piradar_hysell_echogram.png)
*HF Radar echogram from JGR May 2016 Hysell et al*

We believe we can do even better than this at 10% the hardware cost using [Red Pitaya](http://www.redpitaya.com)

## PiRadar Project Description
Initial experiments show that the CPU & PLL on the Raspberry Pi 3 may be capable of [transmitting](https://github.com/ha7ilm/rpitx-app-note) HF radar waveforms with sufficient spatial resolution to resolve interesting atmospheric disturbances.
System architecture is highly flexible, and nearly any single-board computer may be suitable.
$10 DDS chips like the [AD9834](http://www.digikey.com/catalog/en/partgroup/ad9834-ad9838/9595) allow synthesizing frequencies from DC to VHF with arbitrary modulation.

An RF receiver is necessary; one option is using a $20 RTL USB stick with a $50 upconverter board.
The radar system will be documented and described sufficient for a “hackaday” type article enabling citizen scientists and school teachers to build and deploy their own.
Designing a custom PCB will allow substantial cost reduction, critical for adoption in economically disadvantaged areas.

## Competing/Complementary systems
The PiRadar system has two primary functions

1. data transceiver-long range (> 100 km) broadband HF
2. ionospheric radar


### HF long-range infrastructure-less data transceivers

* [ALE](https://en.wikipedia.org/wiki/Automatic_link_establishment) (Automatic Link Establishment)
* [Winlink](http://www.philsherrod.com/Winlink/Radio_Only_Winlink.pdf)

The problems these systems have in common for our experiments and deployments include
1. too expensive radios ~$1000 ham radio transceivers
2. too little instantaneous bandwidth: < 3.5 kHz typically.

These systems fail to use [Shannon-Hartley theorem](https://en.wikipedia.org/wiki/Shannon%E2%80%93Hartley_theorem) optimally.
One can trade bandwidth and/or time for power<-->SNR.
In essence we are proposing a more optimal use of scarce RF resources by using low-power pseudonoise broadband waveforms that other users will scarcely detect.

## Complementary ionospheric radars
We don't think of these systems as competing but rather complementing.
Other types of instruments e.g. optical are also experiencing the revolution of dense networks of small cheap sensors completings large single site sensors.

* [SuperDARN](http://superdarn.usask.ca/): excellent global network running for over 20 years, costing just over [$1 million per site](http://sciencenordic.com/launching-swarm-rockets-find-cause-gps-chaos). SuperDARN observes on timescale of minutes in the 8-20 MHz range. We propose time resolution on timescale of seconds in the 3-10 MHz range.
* [Arecibo](http://www.naic.edu/~phil/hardware/xmiter430/430tx_manual_hagen.pdf) this is a UHF incoherent scatter radar studying the ionosphere from a single site and with mechanical steering. Naturally, a 330 meter dish antenna in the mountains is very expensive.
* [FAST](http://fast.bao.ac.cn/en) and [GBT](https://science.nrao.edu/facilities/gbt/) similar: cost/size/single site

## competing hardware

* [HackRF One](https://greatscottgadgets.com/hackrf/) $300, 20 MHz bandwidth. [HackRF One block diagram](https://github.com/mossmann/hackrf/wiki/Hardware-Components#block-diagrams)
* [BladeRF x40](https://www.nuand.com/blog/product/bladerf-x40/)  $420, 40 MHz bandwidth. [BladeRF block diagram](https://github.com/Nuand/bladeRF/wiki/Architecture#Block_Diagram)
* [Ettus B20x](https://www.ettus.com/product/details/USRP-B205mini-i) $750, 56 MHz bandwidth. Several of the Ettus radios are [sophisticated implementations](https://files.ettus.com/schematics/b200mini/b200mini.pdf) of an [AD9364](http://www.analog.com/media/en/technical-documentation/data-sheets/AD9364.pdf) ecosystem.

The above are all good to excellent choices for their purposes, which often is on-air cellular, Wifi, bluetooth or high-resolution radar. 
However:

* Inexpensive <$100 PCs currently have trouble handling the full bandwidth of these radios.
* we need < 1 MHz bandwidth

These radios take the approach of using a frequency synthesizer and IQ mixer for highly frequency-agile (several GHz) broad bandwidth (tens of MHz) transceivers.

By distinction, our application requires only several MHz of frequency agility and < 1 MHz bandwidth. 
It is possible that we can omit the IQ mixer and external DACs and simply modulate the frequency synthesizer itself, saving a great deal of cost and complexity.

To do so probably requires a microprocessor or FPGA to clock in the preprogrammed modulation sequence.
The AD9834 eval board has a Blackfin MPU enabling control and modulation.

* the [Red Pitaya](http://redpitaya.com/) is a new SDR with onboard CPU and FPGA and ~ 50 MHz bandwidth. It is currently priced at $240 for the bare board.

## Why not standard amateur radio gear?
Normal COTS amateur radio gear struggles to [pass more than about 2.5 kHz instantaneous bandwidth](http://www.nu9n.com/essb_ready_rigs.html) with reasonable amplitude flatness. 

* most nations allow at least 6-10 kHz instantaneous bandwidth for HF amateur radio transmissions, and bandwidth ~ range resolution, so we want the maximum legal bandwidth -- and may employ experimental licenses such as MIT Haystack currently holds to use more than 10 kHz bandwidth.
* due to multiband coverage from 160-10m and beyond, ham radio oriented SDRs cost >$600 and require a desktop PC to operate.
* a partial SDR transceiver is the [Pocket SDR](https://www.kickstarter.com/projects/1703258614/psdr-pocket-hf-sdr-transceiver-with-vna-and-gps/description) for $500 early adopter price, but it is a test device not yet ready for general use according to the creator. We could see if the pricing will change for a future run.

## Other crowd-sourced radio science projects
Numerous other crowd-sourced radio science projects out there, including:

* [Radio Jove](http://www.radiojove.org/SUG/) 20 MHz receiver network
listening to Jupiter's decametric radiation. Seems to use spectrum vs.
time.
* [Aurorasaurus](http://aurorasaurus.org) actually for optical
measurements, but has great citizen use and visualization.



## References
[PLL modulation](http://cp.literature.agilent.com/litweb/pdf/ads15/dgpll/dgpll023.html)

[math of PLL modulation](http://www.aicdesign.org/2003%20PLL%20Slides/L070-Mod&Demod-2UP(9_1_03).pdf)

[Fundamentals of DDS (9 pages)](http://www.analog.com/media/en/training-seminars/tutorials/MT-085.pdf)

[DDS waveform generation (we might be interested in Figure 6 operation)](http://www.analog.com/library/analogdialogue/archives/46-01/DDS_devices.html)

[DDS app note](http://www.thinksrs.com/downloads/PDFs/ApplicationNotes/DDS.pdf)
