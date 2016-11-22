
Mbed arm gcc : https://launchpad.net/gcc-arm-embedded/4.9/4.9-2015-q3-update

1. install mbed-cli
<pre>
$ pip install mbed-cli
</pre>

2.
<pre>
$ mbed compile --supported
</pre>

3.
<pre>
$ mbed target K64F
</pre>

4.
<pre>
$ mbed toolchain GCC_ARM
</pre>

5.
<pre>
$ mbed test --compile
</pre>

6. 
<pre>
$ mbed test --run -n mbed-os-tests-mbedmicro-rtos-mbed-timer
</pre>