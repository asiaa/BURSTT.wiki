### 221 for 192.168.40.221. -t idt for identity matrix.
 
    (casper_venv) homin@homin-5820:~/rfsoc/python3/casper_venv/python_zcu216$ ./zcu216_writeBFM_log_homin.py  221 -t idt


 Warning: bfmID is not specified (please use -b option)

  /home/homin/rfsoc/python3/casper_venv/lib/python3.6/site-packages/numpy/core/fromnumeric.py:748: UserWarning:  Warning: 'partition' will ignore the 'mask' of the MaskedArray.
  a.partition(kth, axis=axis, kind=kind, order=order)

resetting matrix ...
 all parameters reset ...
 elapsed: 3.3998641967773438 sec
 loading the BFM ...
 elapsed: 3.42387318611145 sec
 total elapsed time:  6.823737382888794 sec
 end time:  2025-08-12T05:42:22.236056+00:00
 add entry to log [/home/cyyu/burstt-log/fpga/bfm-fpga221.log]:  2025-08-12T05:42:15.385209+00:00	 192.168.40.221	6.824

 Traceback (most recent call last):

  File "./zcu216_writeBFM_log_homin.py", line 394, in <module>

  BFMLogFile = open( BFMLogName, "a" )
  FileNotFoundError: [Errno 2] No such file or directory: '/home/cyyu/burstt-log/fpga/bfm-fpga221.log'
---------------------------------------