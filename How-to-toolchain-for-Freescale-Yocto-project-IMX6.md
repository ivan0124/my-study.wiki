* Step 1: setup environment
  [[How to build Freescale Yocto project IMX6 ]]
* Step 2: build `toolchain`
<pre>
$ bitbake meta-toolchain
</pre>
* Step 3: install `toolchain` by using `poky-glibc-x86_64-meta-toolchain-cortexa9hf-vfp-neon-toolchain-2.0.1.sh`
<pre>
$ cd fsl-release-bsp/build/tmp/deploy/sdk
$ poky-glibc-x86_64-meta-toolchain-cortexa9hf-vfp-neon-toolchain-2.0.1.sh
</pre>
