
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


[Detailed extensive Red Pitaya receiver modifications](https://translate.google.com/translate?sl=auto&tl=en&js=y&prev=_t&hl=en&ie=UTF-8&u=http%3A%2F%2Fforum.cq-nrw.de%2Fviewtopic.php%3Ff%3D18%26t%3D34&edit-text=&act=url)

[more info from Red Pitaya forums](https://forum.redpitaya.com/viewtopic.php?f=8&t=1524)