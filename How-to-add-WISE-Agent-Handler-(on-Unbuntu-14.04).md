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
![link image](https://github.com/ivan0124/my-study/blob/master/CAgentIoT/image/MyHandler_20160512_3.png)
