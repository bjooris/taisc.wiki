* acronym for **T**ime **A**nnotated **I**nstruction **S**et **C**omputer.
* like any other **ISC** (R**ISC** or C**ISC**) TA**ISC** is a hardware concept. TAISC is currently only available and implemented as a VM (virtual machine).
* TAISC is a middle layer and locates regarding to the OSI model at the very low end of the 2nd layer : the Data Link Layer so just above the PHY.
* TAISC runs on constrained embedded devices and only needs limited resources (core only typical 6KB ROM, 500 bytes RAM).
* MAC's (lower) are written in a C dialect, are platform independent and typically compiled to 1KB ROM, and can be updated on the fly (without the need of restarting the network stack). 
* The Real Time MAC (lower) is being executed by TAISC in little fragments (instructions). In contrast to e.g. RISC where successive instructions are being executed asap one after the other, TAISC instructions are time annotated and executed on time, where time can be derived from any kind of source:
    * hardware e.g. oscillator settling
    * radio standard related e.g. rx-tx-turnaround
    * MAC related e.g. TDMA slot time
* As the radio chip on constrained embedded device is the only link to the outside world and it is a high power consumer we force to run these TAISC instructions (radio primitives) at the highest possible priority.
* The less time critical (no Real Time) upper MAC runs above TAISC in a task or process being supported by the OS. Currently TAISC has been integrated in Contiki and Tinyos. Typical upper MAC functionalities are e.g. encapsulating the payload with the right headers and footers, keeping track of neighbor tables and implementing 
 the update of a TSCH slot.
* TAISC  was compiled towards msp430, ARM-cortex M3 and M9 in combination with these radios: cc1200, cc2520, cc2538 and an in house SDR implementation of the 802.15.4 standard.
* TAISC runs in the Cooja simualtor (RM090: msp430f5437 and cc2520 platform)
* CSMA, TDMA, ContikiMAC are available for TAISC.

# References:
* [snapMAC](http://www.sciencedirect.com/science/article/pii/S1570870514000158)
* [TAISC](https://www.researchgate.net/publication/302476662_TAISC_A_cross-platform_MAC_protocol_compiler_and_execution_engine)


