1. check out the `WISE Agent` source code
<pre>
$svn co https://172.20.2.44/svn/SUSIAccess/SA3.1/trunk/Agent/CAgentIoT
</pre>
2. untar `MyHandler.tar.gz` in `~/CAgentIoT/Modules`
<pre>
$cd ~/CAgentIoT/Modules
$tar xvzf MyHandler.tar.gz
</pre>
1. in directory `~CAgentIoT` add `MyHandler` module in `Makefile.am`, `common_config.mk` and `configure.ac`