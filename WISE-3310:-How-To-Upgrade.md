1. build `bootup SD card`: [[WISE-3310: How to build bootup SD card]]

2. insert `bootup SD card` to WISE-3310

3. login to WISE-3310: root/

4. Copy `bootup SD card` to WISE-3310 `MMC block`
<pre>
$ cd /mk_inand
$ ./mksd-linux.sh /dev/mmcblk0
</pre>