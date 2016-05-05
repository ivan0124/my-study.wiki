# How to setup build code library
<pre>
$sudo apt-get install cmake
$sudo apt-get install build-essential
$sudo apt-get install libssl-dev
$sudo apt-get install libc-ares-dev
$sudo apt-get install uuid-dev
</pre>

# How to test
1. download source code from `http://mosquitto.org/files/source/mosquitto-1.4.1.tar.gz`
2. build source code `mosquitto-1.4.1.tar.gz`
<pre>
$tar xvzf mosquitto-1.4.1.tar.gz
$cmake mosquitto-1.4.1
$make
</pre>

3. find build result  `mosquitto`, `mosquitto_pub`, `mosquitto_sub` 

4. run `MQTT broker` in background
<pre>
$mosquitto -v -d
</pre>