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

3. find build result  `mosquitto`, `mosquitto_pub`, `mosquitto_sub` and `libmosquitto.so.1`

4. run MQTT broker `mosquitto` in background
<pre>
$mosquitto -v -d
</pre>

5. run `mosquitto_sub` to `subscribe` `MQTT topic`, topic name is `iot` . the MQTT broker address is `139.162.35.49`
<pre>
$cd lib
$export LD_LIBRARY_PATH=$(pwd)
$cd ../client
$mosquitto_sub -v -t iot -h 139.162.35.49
</pre>

6. run `mosquitto_pub` to `publish` `MQTT topic`, topic name is `iot` and topic message is `temp 26`. the MQTT broker address is `139.162.35.49`
<pre>
$cd lib
$export LD_LIBRARY_PATH=$(pwd)
$cd ../client
$mosquitto_pub -t iot -m "temp 26" -h 139.162.35.49
</pre>

7. use `tcpdump` to capture MQTT packets. ex:capture packets on `eth0` and write to file `MQTT_PublishFlow.pcap`
<pre>
$tcpdump -i eth0 -s 1500 -w /tmp/MQTT_PublishFlow.pcap
</pre>
![result link](http://139.162.35.49/image/IoT/MQTT_PublishFlow.png)

8. These files for your reference: [MQTT_PublishFlow,pcap](http://139.162.35.49/image/IoT/MQTT_PublishFlow.pcap) [MQTT_SubscribeFlow,pcap](http://139.162.35.49/image/IoT/MQTT_SubscribeFlow.pcap) and [mosquitto-1.4.1.tar.gz](http://139.162.35.49/image/IoT/mosquitto-1.4.1.tar.gz)