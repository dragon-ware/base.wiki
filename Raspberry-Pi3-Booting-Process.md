# Boot Sequence 
* Stage 1 boot is in the on-chip ROM. Loads Stage 2 in the L2 cache    
* Stage 2 is bootcode.bin. Enables SDRAM and loads start.elf
* start.elf loads kernel.img. It then also reads config.txt, cmdline.txt and bcm2835.dtb If the dtb file exists, it is loaded at 0×100 & kernel @ 0×8000 If disable_commandline_tags is set it loads kernel @ 0×0 Otherwise it loads kernel @ 0×8000 and put ATAGS at 0×100
* kernel.img is then run on the ARM.

**Everything is run on the GPU until kernel.img is loaded on the ARM.**

![RaspberryPi booting prcoess](https://github.com/meetbshah/images/blob/master/Boot_steps.png)
