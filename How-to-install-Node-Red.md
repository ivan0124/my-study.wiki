# Install Node.js
<pre>
$sudo apt-get install nodejs
$sudo apt-get install npm
$sudo ln -s /usr/bin/nodejs /usr/bin/node
</pre>

# How to test
1. download source code from `http://mosquitto.org/files/source/mosquitto-1.4.1.tar.gz`
2. build source code `mosquitto-1.4.1.tar.gz`
<pre>
$tar xvzf mosquitto-1.4.1.tar.gz
$cmake mosquitto-1.4.1
$make
</pre>