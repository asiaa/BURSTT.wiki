
***
  
homin@homin-5820:~/rfsoc/python3/casper_venv$ telnet 192.168.40.221  7147
 
  Trying 192.168.40.221...

  Connected to 192.168.40.221.

  Escape character is '^]'.

***
***
  ?rfdc-get-dsa

  #rfdc-get-dsa ADC:0,\_BLK:0,\_DSA:\_0\_dB

  #rfdc-get-dsa ADC:0,\_BLK:1,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:0,\_BLK:2,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:0,\_BLK:3,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:1,\_BLK:0,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:1,\_BLK:1,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:1,\_BLK:2,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:1,\_BLK:3,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:2,\_BLK:0,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:2,\_BLK:1,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:2,\_BLK:2,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:2,\_BLK:3,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:3,\_BLK:0,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:3,\_BLK:1,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:3,\_BLK:2,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:3,\_BLK:3,\_DSA:\_0\_dB

!rfdc-get-dsa ok

***
* setting tile 0, port 2 at 3 db
***
?rfdc-set-dsa 0 2 3

#log info 1619561436.558 raw request\_set\_dsa\_for\_tile:\_0,\_blk:\_2\_to\_3.0\_dB

#rfdc-set-dsa ADC:0,\_BLK:2,\_DSA:\_3\_dB

!rfdc-set-dsa ok
***
* read it back
***
?rfdc-get-dsa

#rfdc-get-dsa ADC:0,\_BLK:0,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:0,\_BLK:1,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:0,\_BLK:2,\_DSA:\_3\_dB

#rfdc-get-dsa ADC:0,\_BLK:3,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:1,\_BLK:0,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:1,\_BLK:1,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:1,\_BLK:2,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:1,\_BLK:3,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:2,\_BLK:0,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:2,\_BLK:1,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:2,\_BLK:2,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:2,\_BLK:3,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:3,\_BLK:0,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:3,\_BLK:1,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:3,\_BLK:2,\_DSA:\_0\_dB

#rfdc-get-dsa ADC:3,\_BLK:3,\_DSA:\_0\_dB

!rfdc-get-dsa ok
***