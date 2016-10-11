## PiRadar Specifications

spec | need to have | nice to have
-----|--------------|-------------
instantaneous TX/RX bandwidth [kHz] | 10 | 100
TX/RX absolute time zero-mean jitter [µs] | 1 | 0.1
absolute frequency error [Hz] | |
absolute timing error [sec] | |
TX/RX center frequency tuning range | 3.5 - 10.15 MHz | 50 kHz to 50 MHz
TX power at filter output [mW] | 10 | 100
node parts cost [US$] | 500 | 200
AC/DC power loss | boots up and runs with no user intervention, regains absolute timestamp within a few minutes via battery-backed RTC or GPS. |

range resolution to first order is ~ c/(2B) where c is speed of light [m/s] and B is instantaneous bandwidth [Hz].
Thus 10 kHz instantaneous bandwidth ~ 15 km range resolution.
Relevant to [Canadian Amateur Radio Regulations](http://www.ic.gc.ca/eic/site/smt-gst.nsf/eng/sf01226.html#t1), 6 kHz ~ 25 km range resolution