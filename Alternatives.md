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
