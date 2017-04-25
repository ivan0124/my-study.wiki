* U-boot path : \<UBOOT_DIR\> as below
<pre>
~fsl-release-bsp/build/tmp/work/imx6dlsabresd-poky-linux-gnueabi/u-boot-fslc/v2015.10+gitAUTOINC+1b6aee73e6-r0/git
</pre>

* Copy `~board/freescale/mx6sabresd` to `~board/freescale/mx6sabresd_ivan`
<pre>
~/fsl-release-bsp/build/tmp/work/imx6dlsabresd-poky-linux-gnueabi/u-boot-fslc/v2015.10+gitAUTOINC+1b6aee73e6-r0/git/board/freescale/mx6sabresd
</pre>

* Copy `include/configs/mx6sabresd.h` to `include/configs/mx6sabresd_ivan.h`
<pre>
$ cp include/configs/mx6sabresd.h include/configs/mx6sabresd_ivan.h
</pre>

* define `CONFIG_LOADADDR` in `\<UBOOT_DIR\>./include/configs/mx6_common.h`