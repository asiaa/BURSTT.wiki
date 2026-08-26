###  Load the identity matrix. IP in the python script.

  -c input channel
  -b output beam

  (casper_venv) homin@homin-5820:~/rfsoc/python3/casper_venv/python_zcu216$ python zcu216_bf32_idt_homin_cmd.py -c 0 -b 0

###  Integration the beamformed spectrum

  -n number of integration
 

 (casper_venv) homin@homin-5820:~/rfsoc/python3/casper_venv/python_zcu216$ python zcu216_bf32_int_homin.py -n 10 -s 192.168.40.221

 For bf32x16a16t7 model, set 
  1. fft_shift = 7
  2. shift_gain = 4
