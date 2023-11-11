### The theory...
Many industrial communication standards, including RS485, recommend or require the use of twisted pair cables for optimal performance.
Adhering to standards ensures compatibility and reliability.

Following recommended practices helps meet performance expectations for several important reasons:

**Noise Immunity:**
Twisted pair cables, with two insulated copper conductors twisted together, cancel out electromagnetic interference (EMI) and radio frequency interference (RFI) from external sources.

**Common-Mode Rejection:**
The twisting of the pair enhances common-mode rejection in RS485 communication, preserving the desired signal while rejecting interference affecting both conductors equally. Long cable runs make them susceptible to common-mode noise. Twisted pair cables maintain signal integrity, crucial for communication networks.

**Signal Integrity:**
Twisted pair cables reduce crosstalk between adjacent pairs and minimize signal degradation over distance, helping maintain signal integrity.

### In practice...
Following the guidelines above, here two examples of good and bad practices when wiring up your RS485 run when using an Ethernet cable.

![Blank diagram (1)](https://github.com/nathanmarlor/foxess_modbus/assets/4704172/fb6ae8e4-6083-4ff0-9dbd-2c8a1f61e1e1)

**You can see how only one twisted pair has been used for the signal, and not 2 pairs.**

If you don't already have some Ethernet cable to spare, don't worry, there is another, more practical and less bulky, solution. Just twist 2 cable together (Check out [this video](https://www.youtube.com/watch?v=aMUFZZZR7d0&ab_channel=JohnPark) to learn how to easily obtain one with the help of a drill).

Notes:
* You may want to consider a shielded cable only for very long run (+10 meters) or very "electrically" noisy environments.
* If your system works fine with using a twisted pair (2 wires) for each line, that's great! You don't need to change the existing wiring if it's already working, but it's advisable to keep this knowledge in mind while extending the line or rewiring for any reason.


_**The takeaway here is that the RS485 signal doesn't carry any power, so it doesn't require any additional copper beyond what a single wire of a twisted pair already has. In fact, putting the two cables together will actually harm your system's performance and resiliency.**_

***

Sources:
1. Wikipedia RS-485 - https://en.wikipedia.org/wiki/RS-485
2. T. C. Lloyd, "Data Communications Principles," Springer Science & Business Media, 2012.
3. RS-485: Recommended Practice for Design and Installation, Belden Inc., https://www.belden.com/blog/industrial-ethernet/rs-485-recommended-practice-for-design-and-installation