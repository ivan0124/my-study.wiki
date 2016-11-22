# Install below tools
Python 2.7 :https://www.python.org/downloads/release/python-2711/

Git: https://git-scm.com/download/win

Mercurial: https://www.mercurial-scm.org/

Mbed arm gcc : https://launchpad.net/gcc-arm-embedded/4.9/4.9-2015-q3-update

1. install mbed-cli
<pre>
$ pip install mbed-cli
</pre>

2. check supported compile
<pre>
$ mbed compile --supported
</pre>

3. set target platform
<pre>
$ mbed target K64F
</pre>

4. set toolchain
<pre>
$ mbed toolchain GCC_ARM
</pre>

5. build code 
<pre>
$ mbed test --compile
</pre>

6. run code on board
<pre>
$ mbed test --run -n mbed-os-tests-mbedmicro-rtos-mbed-timer
</pre>