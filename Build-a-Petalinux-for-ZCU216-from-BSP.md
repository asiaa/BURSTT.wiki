# 1. Download BSP zip file from Xilinx website.

# 2. Create the project. Petalinux is version sensitive, both petalinux and bsp zip file version has to be the same.

***
    homin@homin-5820:~/petalinux/tools/common/petalinux/bin$ petalinux-create -t project -s /home/homin/rfsoc/tools/xilinx-zcu216-v2023.1-05080224.bsp
    INFO: Create project: 
    INFO: Projects: 
    INFO: 	* xilinx-zcu216-2023.1
    INFO: Has been successfully installed to /home/homin/petalinux/tools/common/petalinux/bin/
    INFO: New project successfully created in /home/homin/petalinux/tools/common/petalinux/bin/

***

3. Choose "filesystem-> base -> enable "i2c-tools"

****
     homin@homin-5820:~/petalinux/tools/common/petalinux/bin/xilinx-zcu216-2023.1$ petalinux-config -c rootfs

****
    
4. 
****
    homin@homin-5820:~/petalinux/tools/common/petalinux/bin/xilinx-zcu216-2023.1$ petalinux-build --sdk
    
    ...  takes about 1 hour

    [INFO] Copying SDK Installer...
    [INFO] Successfully built project

****


