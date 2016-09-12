1. checkout Yocto source code
<pre>
$ svn co https://172.20.2.44/svn/essrisc/iMX6/Linux/Gateway/WISE-3310/fsl-yocto-3.10.17_1.0.0/fsl-release-bsp
</pre>

2. generate build folder
<pre>
$ cd ./fsl-release-bsp
$ source fsl-setup-release.sh -b build -e x11
</pre>

3. modify `./fsl-release-bsp/build/conf/local.conf` as `imx6qwise3310` to build WIES-3310.
<pre>
...
MACHINE ??= 'imx6qwise3310'
...
</pre>

4. setup environment
<pre>
$ source ./setup-environment
</pre>

5. build webmin
<pre>
$ cd ~/fsl-release-bsp/build
$ bitbake webmin
</pre>