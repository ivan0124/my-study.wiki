1. check out the `WISE Agent` source code
<pre>
$svn co https://172.20.2.44/svn/SUSIAccess/SA3.1/trunk/Agent/CAgentIoT
</pre>
2. untar [MyHandler.tar.gz](http://139.162.35.49/image/IoT/MyHandler.tar.gz) into `~/CAgentIoT/Modules`
<pre>
$cd ~/CAgentIoT/Modules
$tar xvzf MyHandler.tar.gz
</pre>
3. in directory `~CAgentIoT` modify `Makefile.am`, `common_config.mk` and `configure.ac` to build `MyHandler` module