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

![Blank diagram](https://github.com/nathanmarlor/foxess_modbus/assets/4704172/5b44a5b9-7d62-4f7a-a26e-36f6acd1f522)

**You can see how only one twisted pair has been used for the signal, and not 2 pairs.**
If you really feel you need to use 4 wires, either because you don't rely in the connection or you think it is to flimsy with just a single wire, at least use the 3rd option (labelled "OK WIRING"), that way you will at least retain the noise immunity properties.

If you don't already have some Ethernet cable to spare, don't worry, there is another, more practical and less bulky, solution. Just twist 2 cable together (Check out [this video](https://www.youtube.com/watch?v=aMUFZZZR7d0&ab_channel=JohnPark) to learn how to easily obtain one with the help of a drill).

Notes:
* You may want to consider a shielded cable only for very long run (+10 meters) or very "electrically" noisy environments.
* If your system works fine with using a twisted pair (2 wires) for each line, that's great! You don't need to change the existing wiring if it's already working, but it's advisable to keep this knowledge in mind while extending the line or rewiring for any reason.


_**The takeaway here is that the RS485 signal doesn't carry any power, so it doesn't require any additional copper beyond what a single wire of a twisted pair already has. In fact, putting the two cables together will actually harm your system's performance and resiliency.**_

***

Sources:
1. Wikipedia RS-485 - https://en.wikipedia.org/wiki/RS-485
2. [TI - The RS-485 Design Guide (Rev. D)](https://www.ti.com/lit/an/slla272d/slla272d.pdf?ts=1699719468483)
3. [ABB - RS-485 Design and install best practices](https://library.e.abb.com/public/19382ad529ef49f0803e1ec89fbbf6b3/LVD-EOTKN121U-EN_RS-485designandinstallbestpractices_REVA.pdf)
4. [Parker - RS485 Communications Interface ](https://inverterdrive.com/file/6055-E100-00-Tech-Box-Manual-Modbus-RTU-RS485)
5. [RS-422 and RS-485 Applications eBook](https://advantechfiles.blob.core.windows.net/cms/0a6e0562-79ad-4a40-9475-1a09bf341e01/Whitepaper%20%20PDF%20File/RS422-RS485-ApplicationNote_4218wp-eBook_SmallestFileSize.pdf)
