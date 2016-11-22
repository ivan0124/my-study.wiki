# Install below dependency tools (windows platform)
Python 2.7 :https://www.python.org/downloads/release/python-2711/

Git: https://git-scm.com/download/win

Mercurial: https://www.mercurial-scm.org/

Mbed arm gcc : https://launchpad.net/gcc-arm-embedded/4.9/4.9-2015-q3-update

# Install mbed tools
1. install mbed-cli
<pre>
$ pip install mbed-cli
</pre>

2. create project `myproj`
<pre>
$ mbed new myproj
</pre>

3. check supported compile
<pre>
$ mbed compile --supported
</pre>

4. set target platform
<pre>
$ mbed target K64F
</pre>

5. set toolchain
<pre>
$ mbed toolchain GCC_ARM
</pre>

6. build code 
<pre>
$ mbed test --compile
</pre>

7. run code on board
<pre>
$ mbed test --run -n mbed-os-tests-mbedmicro-rtos-mbed-timer
</pre>