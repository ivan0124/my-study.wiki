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
<pre>
...
SUBDIRS = ...
          Modules/MyHandler \
          ...
...
</pre>
![link image](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/MyHandler_20160512_1.png)

4. in directory `~CAgentIoT`, modify `configure.ac` to generate Makefile of MyHandler module
<pre>
...
AC_CONFIG_FILES([Makefile ...
                ...
                Modules/MyHandler/Makefile
                ...
...
</pre>
![link image](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/MyHandler_20160512_2.png)

5. in directory `~CAgentIoT`, modify `common_config.mk` for top-level Makefile
<pre>
...
module_LIBDIR := $(MODULE_DIR)/MonitoringHandler \
                 ...
                 $(MODULE_DIR)/MyHandler \
                 ...
...
</pre>
![link image](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/MyHandler_20160512_3.png)

6. in `~CAgentIoT/build/Standard/config/module/linux`, add `MyHandler` in `module_config.xml`
![link image](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/MyHandler_20160512_4.png)

7. in `~CAgentIoT/Modules/MyHandler/`, modify MyHandler `Makefile.am`
![link image](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/MyHandler_20160512_5.png)

8. check the build result in `~/CAgentIoT/Release/AgentService/module`. 

   we can find `MyHandler.so` and `MyHandler.so.3.1.30.5318`

9. in the `~/CAgentIoT/Release/AgentService`, run `sudo ./cagent`. 

   we can find `MyHandler log`
  
   ![link image](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/MyHandler_20160512_6.png)