## Milestone candidates
Please feel free to edit.
I have broken these out by category to help team parallelization.

### RF Hardware: testing

1. Replicate Haystack jitter tests (Raspberry Pi, RTL2832-based receiver). The same first step applies to the RP. We need to verify that we can transmit a pseudorandom binary phase coded waveform in a continuous manner, and also that you can record this waveform in complex baseband format. This can be accomplished e.g., using a loopback recording that repeats the transmit sequence for a few hours. If TX and RX stay in sync and the RX is on baseband, then things look good for radar. Having a way to lock the system to a global reference using e.g., GPS would allow the system to work as a radar network. 
2. Understand source of jitter--will it be easier to use external PLL/DDS?
3. Implement jitter fix (code or hardware)
4. Generate simple metric of data bandwidth vs. SNR in AWGN (should reasonably match theory)
5. Build second/third units for field test
6. Initial deployment to other site(s) (Haystack, UNH) for data throughput vs. ionospheric conditions testing. Attempt ionospheric radar.
7. Based on measured data throughput and radar, update specifications/expectations for overall system.

### RF Hardware: design

1. as testing iterates, determine best choices for hardware. Can items 2 and 3 be replaced by Red Pitaya, or item 3 by a DDS?
2. receiver (bandpass filtering to withstand local MW (0.5-1.7 MHz) transmitters)
3. transmitter: Onboard Rpi PLL or?
4. TX/RX switching and loopback
5. transmitter filtering: how to handle 3.5 and 7 MHz vis harmonics (switched LPF probably)
6. lightning protection: we want to provide some sort of protection from static electricity and nearby lightning discharges or the CPU/PLL will quickly be fried.

### Networking

1. Is a simple method quick to implement for field testing?
2. with your chosen method, verify at what data throughput it will break down for 2-hop scenario
3. update system expecations/specifications based on those results
4. document/verify it's easy to add new nodes, and that system doesn't collapse if alternate path is available.

These tests might be accomplished with a packet-loss simulator, even in loopback.

### Sync hardware

1. in concert with RF hardware tests, be sure your RF hardware can correctly handle the 1 PPS from the GPS, and that the node clocking esp. RF generation is actually based on 1 PPS absolute timing
