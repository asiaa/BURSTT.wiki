* [[manual pps]]
* Clock programming files (.txt) are saved in /usr/lib/firmware/ in zcu216 machine
* show clockfiles
>>frame<<
 In [12]: rfdc_zcu216.show_clk_files()
 Out[12]: 
['8A34001_20220214_156M25_all.txt',
 '8A34001_B100M00_rick_Q0-Q11Out100M.txt',
 '8A34001_20220215_all_156M25.txt',
 '250M_PL_125M_SYSREF_10M.txt']

>><<

* sftp to zcu216 as : sftp casper@192.168.40.217; then 'put' the files to local directory, /home/casper. Then 'sudo cp' to /usr/lib/firmware/.
