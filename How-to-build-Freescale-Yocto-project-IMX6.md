* Step1: Host PC install development tools
<pre>
sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat libsdl1.2-de
sudo apt-get install libsdl1.2-dev xterm sed cvs subversion coreutils texi2html docbook-utils python-pysqlite2 help2man make gcc g++ desktop-file-utils libgl1-mesa-dev libglu1-mesa-dev mercurial autoconf automake groff curl lzop asciidoc
sudo apt-get install u-boot-tools
</pre>

* Step2: Setting up the repo utility
<pre>
$ mkdir ~/bin (this step may not be needed if the bin folder already exists)
$ curl http://commondatastorage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
$ chmod a+x ~/bin/repo
</pre>

* Step3: Yocto Project Setup
<pre>
$ git config --global user.name "Your Name"
$ git config --global user.email "Your Email"
$ git config --list

$ mkdir fsl-release-bsp
$ cd fsl-release-bsp
$ repo init -u git://git.freescale.com/imx/fsl-arm-yocto-bsp.git -b imx-4.1.15-1.0.0_ga
$ repo sync
</pre>

* Step4: Build Image
<pre>
$ MACHINE='imx6dlsabresd' source setup-environment ./build
$ bitbake core-image-minimal
</pre>

* Step4-1: If a new terminal window is opened or the machine is rebooted after a build directory(e.g. `build`) is set up
<pre>
$ source setup-environment build
</pre>

* Step5: The `.sdcard image` contains U-Boot, the kernel
and the rootfs completely set up for use on an SD card. you can find .sdcard image in `\<build directory\>/tmp/deploy/images`

![result link](https://github.com/ivan0124/my-study/blob/master/image/20170412_imx6.png)

* Step6: Flashing an SD card image
<pre>
$ sudo dd if=<image name>.sdcard of=/dev/sd<partition> bs=1M && sync

ex:
$　sudo dd if=core-image-minimal-imx6dlsabresd-20170411085351.rootfs.sdcard of=/dev/sdb bs=1M && sync
</pre>