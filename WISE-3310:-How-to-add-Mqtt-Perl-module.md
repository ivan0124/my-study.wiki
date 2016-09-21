1. add bb file [libnet-mqtt-perl_1.21.bb](https://github.com/ivan0124/my-study/blob/master/image/libnet-mqtt-perl_1.21.bb) in 

    `~/fsl-release-bsp/sources/meta-advantech/recipes-support/perl/`

2. source build environment
<pre>
$ cd ~/fsl-release-bsp
$ source setup-environment build
</pre>

3. build `libnet-mqtt-perl_1.21` moudle
<pre>
$ bitbake libnet-mqtt-perl
</pre>

4. get rpm file `libnet-mqtt-perl-1.21-r1.cortexa9hf_vfp_neon.rpm`
<pre>
$ cd ~/fsl-release-bsp/build/tmp/deploy/rpm/cortexa9hf_vfp_neon/
</pre>