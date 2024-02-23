1. Create an application.
***
     homin@homin-5820:~/petalinux/tools/common/petalinux/bin/zcu216_v2022_1$ petalinux-create -t apps --name helloworld-app --template c
     INFO: Create apps: helloworld-app
     INFO: New apps successfully created in /home/homin/petalinux/tools/common/petalinux/bin/zcu216_v2022_1/project-spec/meta-user/recipes-apps/helloworld-app
***
2. Enable that application by enabling "user packages" -> "helloworld-app"
****
    homin@homin-5820:~/petalinux/tools/common/petalinux/bin/zcu216_v2022_1$ petalinux-config -c rootfs

****

3. 
****
    homin@homin-5820:~/petalinux/tools/common/petalinux/bin/zcu216_v2022_1$ petalinux-config 
