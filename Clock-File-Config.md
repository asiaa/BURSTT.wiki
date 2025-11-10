# Clock Sync.
For LMK04828, make N=1 at PLL1. i.e. 10MHz external input, the PLL locking freq. has to be 10MHz. That will make the phase consistent no matters power cycling. Reference clock file = 20251107.

# * LMX 2594 
# * Multi-chip sync [TI LMK](https://www.ti.com/lit/an/snaa294/snaa294.pdf?ts=1720737764619&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FLMK04828)
* Refer to LMX2594 datasheet, check on the block diagram.
![Config_LMX2594_1](https://github.com/asiaa/BURSTT/assets/1265867/2f551b0b-1441-4938-b11a-997fe597d89f)

![image](https://github.com/asiaa/BURSTT/assets/1265867/6d152fea-494d-422b-8d9a-7d7954a54763)

* Clock input to LMX 2594 is a reference clock. It has it own VCO to generate the desired frequency up to 15GHz. 


