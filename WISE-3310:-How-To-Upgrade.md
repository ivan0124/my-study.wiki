1. build `boot up SD card`: [[WISE-3310: How to build bootup SD card]]

2. insert `boot up SD card` to WISE-3310 to boot up

3. login to WISE-3310: root/

4. Copy `boot up SD card` to WISE-3310 `MMC block`
<pre>
$ cd /mk_inand
$ ./mksd-linux.sh /dev/mmcblk0
</pre>

5. remove `boot up SD card` and reboot