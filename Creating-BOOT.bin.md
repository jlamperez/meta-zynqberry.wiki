* Once we have created FSBL we are ready to create the boot.bin.
* In XSDK, we **click in the FSBL proyect** we have created (in the root) and we go to **Xilinx Tools-> Create Boot Image**, this window will show up:

![Open_create_boot_image](https://github.com/jlamperez/tuto_images/blob/master/images/Create_boot_image.png)

* Here we need to add u-boot.elf created from yocto proyect and click Create Image.
* In my case **u-boot.elf** is locate in /home/jlamperez/zynqberry-pxfmini-uav-yocto/krogoth_2.1.2/poky/build/tmp/deploy/images/zynqberry/u-boot.elf

![bootbin_create](https://github.com/jlamperez/tuto_images/blob/master/images/bootbin_creat.png)