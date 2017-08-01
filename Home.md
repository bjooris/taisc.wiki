**TAISC**

* acronym for **T**ime **A**nnotated **I**nstruction **S**et **C**omputer.
* like any other ISC (RISC or CISC) TAISC is a hardware concept and currently it is implemented as a VM (virtual machine).
* TAISC  was compiled towards msp430, ARM-cortex M3 and M9.
* TAISC is a middle layer and locates at the very low end of the 2nd layer (just above the PHY) of the OSI model: Data Link Layer.
* TAISC runs on constrained embedded devices and only needs limited resources (typical 10KB ROM, 2K RAM).
* MAC's (lower) are written in a C dialect, are platform independent and typically compiled to 2KB ROM, and can be updated on the fly (without restarting the network stack). 
* The Real Time lower MAC is being executed by TAISC in little fragments (instructions). 
* On constrained embedded devices the radio is the only link to the world, 
* TAISC is  with a hardware independent north bound interface.
* The less time critical (no Real Time) upper MAC runs above TAISC.



