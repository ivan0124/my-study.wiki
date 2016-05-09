1. check out source code in `Ubuntu 14.04 32bit`
<pre>
svn co https://172.20.2.44/svn/SUSIAccess/SA3.1/trunk/Agent/CAgentIoT
</pre>

2. install build code library and source code
<pre>
$ ./CAgentIoT/build/Standard/script/Ubuntu/pre-install_chk.sh -devel
$ sudo apt-get install build-essential libssl-dev libc-ares-dev uuid-dev autotools-dev autoconf libxml2-dev libcurl4-openssl-dev libx11-dev libxext-dev libmodbus-dev
$ sudo apt-get install mosquitto-dev
</pre>

3. install MQTT `mosquitto` build code header
<pre>
$cd ./CAgentIoT/Library3rdParty/mosquitto-1.3.4
$make
$make install
</pre>

4. replace `~/CAgentIoT/Library/Log/build.sh` by [build.sh](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/build.sh)

5. start to build code
<pre>
$cd ~/CAgentIoT/build/Standard
$sudo ./autobuild_autotools.sh 3.1.30 wise-3310
</pre>

6. checkout the build result `cagent`, `agent_config.xml`
<pre>
$cd ~/CAgentIoT/Release/AgentService
</pre>

7. specify `WISE-PaaS` server address in `agent_config.xml`
![image result](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/cagent_20160509_2.png)

8. connect to `WISE-PaaS` and add device by `DevID` which can be found in `agent_config.xml`
![image result](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/cagent_20160509_4.png)

9. run `cagent`
<pre>
$cd ~/CAgentIoT/Release/AgentService
$sudo ./cagent
</pre>

10. check the `WISE-PaaS` and you can see the on the web page.
![image result](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/cagent_20160509_5.png)