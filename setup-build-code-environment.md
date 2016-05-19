1. check out source code in `Ubuntu 14.04 32bit`
<pre>
svn co https://172.20.2.44/svn/SUSIAccess/SA3.1/trunk/Agent/CAgentIoT
</pre>

2. install build code library and source code
<pre>
$ ./CAgentIoT/build/Standard/script/Ubuntu/pre-install_chk.sh -devel
$ sudo apt-get install build-essential libssl-dev libc-ares-dev uuid-dev autotools-dev autoconf libxml2-dev libcurl4-openssl-dev libx11-dev libxext-dev libmodbus-dev
$ sudo apt-get install mosquitto-dev libtool
</pre>

3. install MQTT `mosquitto` build code header
<pre>
$cd ./CAgentIoT/Library3rdParty/mosquitto-1.3.4
$make
$make install
</pre>

4. start to build code
<pre>
$cd ~/CAgentIoT/build/Standard
$sudo ./autotools.sh
</pre>

5. checkout the build result `cagent`, `agent_config.xml`
<pre>
$cd ~/CAgentIoT/Release/AgentService
</pre>

6. specify `WISE-PaaS` server address in `agent_config.xml`
![image result](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/cagent_20160509_2.png)

7. connect to `WISE-PaaS` and add device by `DevID` which can be found in `agent_config.xml`
![image result](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/cagent_20160509_4.png)

8. run `cagent`
<pre>
$cd ~/CAgentIoT/Release/AgentService
$sudo ./cagent
</pre>

9. check the `WISE-PaaS` and you can see the `device` on the web page.
![image result](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/cagent_20160509_5.png)