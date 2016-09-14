1. RPM location
<pre>
$ cd ~/fsl-release-bsp/build/tmp/deploy/rpm/cortexa9hf_vfp_neon/
</pre>
2. build log files ( `log.task_order`, `log.do_patch`...)
<pre>
$ cd ~/fsl-release-bsp/build/tmp/work/cortexa9hf-vfp-neon-poky-linux-gnueabi/webmin/1.620-r0/temp/
</pre>

3. package filse to install
<pre>
$ cd ~/fsl-release-bsp/build/tmp/work/cortexa9hf-vfp-neon-poky-linux-gnueabi/webmin/1.620-r0/package/
</pre>

4. How to install RPM
<pre>
$ rpm -ivh --replacepkgs xxxx.rpm 
</pre>

5. How to extract RPM to files without install
<pre>
$ rpm2cpio xxxx.rpm | cpio -idmv
</pre>