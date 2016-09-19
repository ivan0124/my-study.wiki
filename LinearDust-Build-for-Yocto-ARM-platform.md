1. download source code: https://172.20.2.44/svn/essrisc/IoT/source/Projects/LinearDust_smartmeshIP/savedustconfig

2. setup environment for building Yocto ARM file
<pre>
$ cd ./savedustconfig
$ source yocto_arm_env
</pre>
 
3. `yocto_arm_env` script content:
<pre>
source /opt/poky/1.5.3/environment-setup-cortexa9hf-vfp-neon-poky-linux-gnueabi
export ROOTFS=`${CC} -print-sysroot`
export CONF_FLAGS=--host=arm-poky-linux-gnueabi
</pre>

4. generate Makefile for Yocto ARM
<pre>
$ ./configure --host=arm-poky-linux-gnueabi --enable-serialmux=no
</pre>

5. build code
<pre>
$ make
</pre>

6. output 6 binarys (`savedustwsn`, `resetdustwsn`, `restoredustwsn`, `exchangedustwsn`, `listmote`, `nrdustwsn`)
