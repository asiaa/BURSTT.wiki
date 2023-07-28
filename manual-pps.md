* import casperfpga
* In [475]: fpga=casperfpga.CasperFpga("192.168.40.221")
* In [476]: fpga.write_int('control',0)
* In [477]: fpga.write_int('control',4)
* In [478]: fpga.write_int('control',0)
* In [479]: fpga.write_int('control',0x100)
* In [480]: fpga.write_int('control',0)
* In [481]: fpga.write_int('control',0x100)
* In [482]: fpga.write_int('control',0)
