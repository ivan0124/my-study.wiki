1. check out the `WISE Agent` source code
<pre>
$svn co https://172.20.2.44/svn/SUSIAccess/SA3.1/trunk/Agent/CAgentIoT
</pre>
2. untar [MyHandler.tar.gz](http://139.162.35.49/image/IoT/MyHandler.tar.gz) into `~/CAgentIoT/Modules`
<pre>
$cd ~/CAgentIoT/Modules
$tar xvzf MyHandler.tar.gz
</pre>
3. in directory `~CAgentIoT`, modify `Makefile.am` to generate Makefile of MyHandler module
![link image](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/MyHandler_20160512_7.png)

4. in directory `~CAgentIoT`, modify `configure.ac` to generate Makefile of MyHandler module
![link image](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/MyHandler_20160512_8.png)

5. in directory `~CAgentIoT`, modify `common_config.mk` for top-level Makefile
![link image](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/MyHandler_20160512_9.png)

6. in `~CAgentIoT/build/Standard/config/module/linux`, add `MyHandler` in `module_config.xml`
![link image](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/MyHandler_20160512_10.png)

7. in `~CAgentIoT/Modules/MyHandler/`, modify MyHandler `Makefile.am`
![link image](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/MyHandler_20160512_11.png)

8. build code
<pre>
$cd ~/CAgentIoT/build/Standard
$sudo ./autobuild.sh
</pre>
9. check the build code result, we can find `MyHandler.so` and `MyHandler.so.3.1.30.5318`
<pre>
$cd ~/CAgentIoT/Release/AgentService/module
$ls 
</pre>

   ![link image](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/MyHandler_20160512_12.png)

10. run WISE Agent, we can find MyHandler log.
<pre>
$cd ~/CAgentIoT/Release/AgentService
$sudo ./cagent 
</pre>
  
   ![link image](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/MyHandler_20160512_6.png)