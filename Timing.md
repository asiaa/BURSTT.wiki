# External 10MHz

* If external 10MHz presented correctly, LED,DS1, on the CLK104 will light.
* [LMK04828 data sheet](https://www.ti.com/lit/gpn/lmk04828)
* Read back the registers from LMK04828: address 0x188, bit 4 = 1, LED is not lit, =0, LED is lit.
* Register  0x182 bit 1 = PLL1 DLD(data lock detector) is set. 
* Register  0x183 bit 1 = PLL2 DLD(data lock detector) is set.
* 0x188 bit 4 = 0 while 0x182 bit 1 and 0x183 bit 1 are all set.
* Currently this can be checked by running 
 `casper@localhost:~/bin$  sudo ./prg_clk104_rfpll -lmk /lib/firmware/LMK04828B_B3000M_200M_MTS_SYSREF_5M_Clk0_dis_sync_20230316.txt
 `
