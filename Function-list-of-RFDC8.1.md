 homin@homin-5820:~$ telnet 192.168.40.221  7147
 Trying 192.168.40.221...
 Connected to 192.168.40.221.
 Escape character is '^]'.
 #version-connect katcp-library v0.2.0-295-g5b314db-dirty 2024-01-11T03:34:31
 #version-connect katcp-protocol 5.0-M
 #version-connect kernel 5.4.0-xilinx-v2020.2 #1\_SMP\_Thu\_Jul\_15\_16:49:16\_UTC\_2021
 ?help
  #help client-list displays\_client\_list\_(?client-list)

  #help listener-create accept\_new\_duplex\_connections\_on\_given\_interface\_(?listener-  create\_label\_[port\_[interface\_[group]]])

  #help system-info report\_server\_information\_(?system-info)
  #help version version\_operations\_(?sensor\_[add\_module\_version\_[mode]|remove\_module])
 #help sensor sensor\_operations\_(?sensor\_[list|create|relay\_job-name])

 #help process register\_a\_process\_command\_(?process\_executable\_help-string\_[mode]

 #help job job\_operations\_(?job\_[list|process\_notice-name\_exec://executable-file|network\_notice- name\_katcp://net-host:remote-port|watchdog\_job-name|match\_job-name\_inform-message|stop\_job-name])

 #help arb arbitrary\_callback\_manipulation\_(?arb\_[list]

 #help define runtime\_definitions\_(?define\_[mode\_name]

 #help notice notice\_operations\_(?notice\_[list|watch|wake])

 #help dispatch dispatch\_operations\_(?dispatch\_[list])

 #help rfdc-set-imr-mode set\_IMR\_filter\_mode\_(?rfdc-set-imr-mode\_dac-tile-idx\_dac-blk- idx\_0(lowpass)|1(highpass))

 #help rfdc-get-imr-mode get\_IMR\_filter\_mode\_(?rfdc-get-imr-mode\_dac-tile-idx\_dac-blk-idx)

 #help rfdc-set-invsincfir set\_inverse\_sinc\_fir\_mode\_(?rfdc-set-invsincfir\_dac-tile-idx\_dac-blk-idx)

 #help rfdc-get-invsincfir get\_inverse\_sinc\_fir\_mode\_(?rfdc-get-invsincfir\_dac-tile-idx\_dac-blk-idx)

 #help rfdc-invsincfir-enabled check\_if\_inverse\_sinc\_fir\_is\_enabled\_(?rfdc-invsincfir-enabled\_dac-tile-idx\_dac-blk-idx)

 #help rfdc-set-vop set\_output\_current\_in\_micro\_amp\_(?rfdc-set-vop\_dac-tile-idx\_dac-blk-idx\_output-current-uA)

 #help rfdc-get-output-current get\_output\_current\_in\_micro\_amp\_(?rfdc-get-output-current\_dac-tile-idx\_dac-blk-idx)
 #help rfdc-set-adc-thresh set\_ADC\_threshold\_settings\_(?rfdc-get-adc-thresh\_tile-num\_block-num\_thresh-settings)
 #help rfdc-get-adc-thresh get\_ADC\_threshold\_settings\_(?rfdc-get-adc-thresh\_tile-num\_block-num)

 #help rfdc-set-cal-mode set\_ADC\_calibration\_mode\_(?rfdc-set-cal-mode\_tile-num\_block-num\_1(mode\_1)|2(mode\_2))

 #help rfdc-get-cal-mode get\_ADC\_calibration\_mode\_(?rfdc-get-cal-mode\_tile-num\_block-num)

 #help rfdc-disable-user-coeffs disable\_ADC\_cal\_coeffs\_set\_by\_user\_(?rfdc-disable-user-coeffs\_tile-num\_block-num\_cal-blk-id)

 #help rfdc-set-cal-coeffs set\_calibration\_coeffs\_for\_cal\_block\_(?rfdc-get-cal-freeze\_tile-num\_block-num\_cal-blk-id\_coeff0-7)

 #help rfdc-get-cal-coeffs get\_calibration\_coeffs\_for\_cal\_block\_(?rfdc-get-cal-freeze\_tile-num\_block-num\_cal-blk-id)

 #help rfdc-set-cal-freeze set\_background\_calibration\_freeze\_settings\_(?rfdc-set-cal-freeze\_tile-num\_block-num\_0(unfreeze)|1(freeze))

 #help rfdc-get-cal-freeze get\_background\_calibration\_freeze\_settings\_(?rfdc-get-cal-freeze\_tile-num\_block-num)

 #help rfdc-set-dsa set\_digital\_step\_attenuator\_values\_(?rfdc-set-dsa\_tile-num\_block-num\_atten-db)

 #help rfdc-get-dsa get\_digital\_step\_attenuator\_values\_(?rfdc-get-dsa\_adc-tile-idx\_adc-blk-idx)

 #help rfdc-mts-report provide\_detailed\_mts\_marker\_report\_(?rfdc-mts-report)

 #help rfdc-report-mts-latency report\_latency\_from\_mts\_(?rfdc-report-mts-latency)

 #help rfdc-run-mts run\_multi-tile\_synchronization\_(?rfdc-run-mts\_tile-mask)

 #help rfdc-get-clk-src get\_adc|dac\_converter\_clock\_source\_(?rfdc-get-clk-src\_tile-num\_adc|dac)

 #help rfdc-pll-lock-status show\_adc|dac\_converter\_pll\_lock\_status\_(?rfdc-pll-lock-status\_tile-num\_adc|dac)

 #help rfdc-set-pll-config dynamically\_config\_pll\_for\_adc|dac\_converter\_(?rfdc-set-pll-config\_tile- num\_adc|dac\_clk-src\_pll-ref-freq\_sample-rate)

#help rfdc-get-pll-config get\_pll\_config\_for\_adc|dac\_converter\_(?rfdc-get-pll-config\_tile-num\_adc|dac)

 #help rfdc-update-nco set\_fine\_mixer\_freq\_and\_phase\_for\_adc|dac\_converter\_tile\_and\_blk\_(?rfdc-update-nco)\_(?rfdc-update-nco\_tile-idx\_blk-idx\_adc|dac\_nco-ghz\_[phase]\_[trigger])

#help rfdc-set-mixer-event-source set\_source\_for\_mixer\_update\_events\_for\_adc|dac\_converter\_tile\_and\_blk\_(?rfdc-set-mixer-event-source\_tile-idx\_blk-idx\_adc|dac

#help rfdc-set-mixer-scale set\_mixer\_scale\_for\_adc|dac\_converter\_tile\_and\_blk\_(?r
fdc-set-mixer-scale\_tile-idx\_blk-idx\_adc|dac\_mixer-scale\_[trigger]

#help rfdc-set-coarse-mixer-freq set\_coarse\_mixer\_freq\_for\_adc|dac\_converter\_tile\_and\_blk\_(?rfdc-set-coarse-mixer-freq\_tile-idx\_blk-idx\_adc|dac\_coarse-freq\_[trigger]

#help rfdc-set-mixer-type set\_mixer\_type\_for\_adc|dac\_converter\_tile\_and\_blk\_(?rfdc-set-mixer-type\_tile-idx\_blk-idx\_adc|dac\_mixer-type\_[trigger]

#help rfdc-set-mixer-mode set\_mixer\_mode\_for\_adc|dac\_converter\_tile\_and\_blk\_(?rfdc-set-mixer-mode\_tile-idx\_blk-idx\_adc|dac\_mixer-mode\_[trigger]

#help rfdc-get-mixer-settings get\_adc|dac\_mixer\_settings\_for\_tile\_and\_blk\_(?rfdc-get-mixer-setings\_tile-idx\_blk-idx\_[adc|dac]

#help rfdc-set-qmc-settings set\_qmc\_settings\_delay\_for\_adc|dac\_converter\_(?rfdc-set-qmc-settings\_tile-num\_block-num\_adc|dac)

#help rfdc-get-qmc-settings get\_qmc\_settings\_delay\_for\_adc|dac\_converter\_(?rfdc-get-qmc-settings\_tile-num\_block-num\_adc|dac)

#help rfdc-set-coarse-delay set\_coarse\_delay\_for\_adc|dac\_converter\_(?rfdc-set-coarse-delay\_tile-num\_block-num\_adc|dac\_coarse-delay\_update-source)

#help rfdc-get-coarse-delay get\_coarse\_delay\_for\_adc|dac\_converter\_(?rfdc-get-coarse-delay\_tile-num\_block-num\_adc|dac)

#help rfdc-set-nyquist-zone set\_nyquist\_zone\_for\_adc|dac\_converter\_(?rfdc-set-nyquist-zone\_tile-num\_block-num\_adc|dac\_1(odd)|2(even))

#help rfdc-get-nyquist-zone get\_nyquist\_zone\_for\_adc|dac\_converter\_(?rfdc-get-nyquist-zone\_tile-num\_block-num\_adc|dac)

#help rfdc-get-datawidth get\_converter\_datawidth\_at\_pl\_interface\_(?rfdc-get-datawidth\_tile-num\_block-num\_adc|dac)

#help rfdc-get-datatype get\_converter\_data\_type(?rfdc-get-datatype\_tile-num\_block-num\_adc|dac)

#help rfdc-get-fab-rdvld-words get\_read\_pl\_data\_date\_for\_converter\_(?rfdc-get-fab-rdvld-words\_tile-num\_blk-num\_adc|dac)

#help rfdc-get-fab-wrvld-words get\_write\_pl\_data\_rate\_for\_converter\_(?rfdc-get-fab-wrvld-words\_tile-num\_blk-num\_adc|dac)

#help rfdc-set-fab-clkdiv-out set\_converter\_pl\_clk\_divider\_(?rfdc-set-fab-clkdiv-out\_tile-num\_adc|dac\_clkdiv)

#help rfdc-get-fab-clkdiv-out get\_converter\_pl\_clk\_divider\_(?rfdc-get-fab-clkdiv-out\_tile-num\_adc|dac)

#help rfdc-get-fab-clk-freq get\_programmed\_pl\_clk\_frequency\_(?rfdc-get-fab-clk-freq\_tile-num\_adc|dac)

#help rfdc-update-event trigger\_update\_event\_(?rfdc-update-event\_tile-idx,\_block-idx\_adc|dac\_event-trigger)

#help rfdc-get-master-tile get\_master\_tile\_for\_rfdc\_adcs\_(?rfdc-get-master-tile)

#help rfdc-block-status get\_converter\_tile\_block\_status\_(?rfdc-block-status\_tile-idx\_block-idx\_adc|dac)

#help rfdc-startup startup\_target\_converter\_tile\_(?rfdc-startup\_tile-num\_adc|dac)

#help rfdc-shutdown shutdown\_target\_converter\_tile\_(?rfdc-shutdown\_tile-num\_adc|dac)

#help rfdc-status report\_tile\_status,\_state,\_pll\_info\_(?rfdc-status)

#help rfdc-driver-ver get\_rfdc\_library\_version\_(?rfdc-driver-ver)

#help rfdc-init initialize\_rfdc\_driver\_(?rfdc-init)

#help rfdc-progpll program\_onboard\_plls\_(?rfdc-progpll\_lmk|lmx\_[tcs-file-name])

#help rfdc-upload-rfclk upload\_tics\_txt\_register\_file\_for\_programming\_rf\_plls\_(?rfdc-upload-rfclk\_[tcs-file-name\_[port\_[length\_[timeout]]]])

#help dto manage\_device\_tree\_overlay\_(?dto\_apply|remove)

#help capture-stop stops\_a\_data\_capture

#help capture starts\_a\_data\_capture

#help chassis-led set\_a\_chassis\_led\_(?chassis-led\_led\_state)

#help chassis-start initialise\_chassis\_interface

#help tap-dhcp start\_dhcp\_on\_a\_tap\_instance\_(?tap-dhcp\_tap-name)

#help tap-route-add add\_a\_route\_(?tap-route\_tap-name\_gateway\_network\_mask

#help tap-multicast-remove remove\_a\_multicast\_group\_(?tap-multicast-remove\_tap-name\_multicast-address

#help tap-multicast-add join\_a\_multicast\_group\_(?tap-multicast-add\_tap-name\_[recv|send]\_multicast-address+hosts
#help tap-arp-config set\_several\_arp\_parameters\_(?tap-arp-config\_register-name\_[mode|valid-timeout|query-start|query-stop|query-step|announce-start|announce-stop|announce-step])
#help tap-ip-config change\_ip\_settings\_for\_tap\_instance\_(?tap-ip-config\_register-name\_ip-address[/subnet-size]\_gateway)

#help tap-arp-reload instruct\_arp\_logic\_to\_requery\_all\_stations\_(?tap-arp-reload\_register-name)

#help tap-info displays\_diagnostics\_for\_a\_tap\_instance\_(?tap-info\_register-name)

#help tap-stop deletes\_a\_tap\_instance\_(?tap-stop\_register-name)

#help tap-start start\_a\_tap\_instance\_(?tap-start\_(?tap-start\_tap-device\_register-name\_ip-address\_[port\_[mac\_[gateway]]])

#help delbof deletes\_a\_gateware\_image\_(?delbof\_image-file)

#help listbof display\_available\_bof\_files\_(?listbof)

#help listdev lists\_available\_registers\_(?listdev\_[size|detail]

#help status compatebility\_alias\_for\_fpgastatus,\_use\_fpgastatus\_in\_new\_code\_(?status)

#help fpgastatus display\_if\_the\_fpga\_is\_programmed\_(?fpgastatus)

#help wordread read\_hex\_words\_from\_a\_named\_register\_(?wordread\_name\_word-offset:bit-offset\_word-count)
#help wordwrite write\_hex\_words\_to\_a\_named\_register\_(?wordwrite\_name\_index\_value+)

#help read read\_binary\_data\_from\_a\_named\_register\_(?read\_name\_byte-offset:bit-offset\_byte-length:bit-length)

#help write write\_binary\_data\_to\_a\_named\_register\_(?write\_name\_byte-offset:bit-offset\_value\_byte-length:bit-length)

#help meta more\_info\_abt\_design(key\_parent\_field\_value)

#help register name\_a\_memory\_location\_(?register\_name\_position\_bit-offset\_length)

#help clobber permit\_or\_disallow\_redefinition\_of\_existing\_registers\_(?clobber\_[on|off])

#help lockdev lock\_fpga\_programmability\_(?lockdev\_[key\_optional].\_if\_key\_ommitted,\_current\_connection\_parameters\_used)

#help devkey retrieve\_the\_fpga\_programmability\_locking\_key\_(?devkey)

#help unlockdev unlock\_the\_fpga\_programmability\_(?unlockdev\_[key].\_key\_optional\_if\_locked\_with\_no\_key\_parameter\_during\_current\_connection)

#help progdev program\_the\_fpga\_(?progdev\_[filename])

#help uploadbin upload\_and\_program\_a\_bitstream\_(?uploadbin\_[port\_[length\_[timeout]]])

#help upload compatebility\_alias\_for\_?progremote\_(?upload\_[port\_[length\_[timeout]]])

#help progremote upload\_and\_program\_a\_(possibly\_compressed)\_bof/fpg\_file\_(?progremote\_[port\_[length\_[timeout]]])

#help saveremote upload\_a\_.bof\_or\_.fpg\_file\_to\_the\_roach\_filesystem\_(?saveremote\_port\_filename\_[length\_[timeout]])

#help uploadbof compatebility\_alias\_for\_?saveremote\_(?uploadbof\_port\_filename\_[length\_[timeout]])

#help phywatch returns\_the\_watchdog\_counter\_value\_of\_phy\_chip\_on\_mezzanine\_card\_(?phywatch\_mezzanine_card\_phy_number)

#help phyprog programs\_firmware\_onto\_phy\_chip\_on\_mezzanine\_card\_(?phyprog\_mezzanine_card\_phy_number\_[file\_<filename>]\_[force])

#help finalise mark\_register\_definitions\_as\_complete\_(?finalise)

#help mode mode\_change\_command\_(?mode\_[new-mode])

#help version-list list\_versions\_(?version-list)

#help sensor-limit adjust\_sensor\_limits\_(?sensor-limit\_[sensor]\_[min|max]\_value)

#help sensor-value query\_a\_sensor\_(?sensor-value\_sensor)

#help sensor-sampling configure\_sensor\_(?sensor-sampling\_sensor\_[strategy\_[parameter]])

#help sensor-list lists\_available\_sensors\_(?sensor-list\_[sensor])

#help watchdog pings\_the\_system\_(?watchdog)

#help log-record generate\_a\_log\_entry\_(?log-record\_[priority]\_message)

#help log-default sets\_the\_minimum\_reported\_log\_priority\_for\_all\_new\_connections\_(?log-default\_[priority])

#help log-limit sets\_the\_minimum\_reported\_log\_priority\_for\_the\_current\_connection\_(?log-local\_[priority])

#help log-level sets\_the\_minimum\_reported\_log\_priority\_(?log-level\_[priority])

#help help displays\_this\_help\_(?help\_[command])

#help restart restarts\_the\_system\_(?restart)

#help halt shuts\_the\_system\_down\_(?halt)

#help search search\_[tag1\_tag2\_...]

#help set set\_[key]\_[value\_value\_...]\_to\_database

#help get get\_[key]\_(n)\_from\_database\_(n\_optional)

#help dict dict\_[key]\_{key0:value0,key1:value1,...}

!help ok 123
?rfdc-driver-ver
#rfdc-driver-ver version:\_8.100000
!rfdc-driver-ver ok
