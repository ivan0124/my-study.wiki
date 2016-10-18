1. install packages (for Ubuntu)
<pre>
$ sudo apt-get update
$ sudo apt-get install -y gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat libsdl1.2-dev xterm
$ sudo apt-get install -y sed cvs coreutils texi2html docbook-utils python-pysqlite2 help2man desktop-file-utils libgl1-mesa-dev libglu1-mesa-dev mercurial autoconf automake groff curl lzop asciidoc
</pre>

2. checkout Yocto source code
<pre>
$ svn co https://172.20.2.44/svn/essrisc/iMX6/Linux/Gateway/WISE-3310/fsl-yocto-3.10.17_1.0.0/fsl-release-bsp
</pre>

3. generate build folder
<pre>
$ cd ./fsl-release-bsp
$ source fsl-setup-release.sh -b build -e x11
</pre>

4. modify `./fsl-release-bsp/build/conf/local.conf` as `imx6qwise3310` to build WIES-3310.
<pre>
...
MACHINE ??= 'imx6qwise3310'
...
</pre>

5. setup environment (specify build folder)
<pre>
$ source ./setup-environment build
</pre>

6. build webmin
<pre>
$ cd ~/fsl-release-bsp/build
$ bitbake webmin
</pre>

7. build result ( ex: webmin )
<pre>
~/fsl-release-bsp/build/tmp/work/cortexa9hf-vfp-neon-poky-linux-gnueabi/webmin/1.620-r0
</pre>

8. webmin build result - `package` folder. so we know webmin is installed in WISE-3310 `/usr/lib/webmin/webmin`
<pre>
~/fsl-release-bsp/build/tmp/work/cortexa9hf-vfp-neon-poky-linux-gnueabi/webmin/1.620-r0/package
</pre>
