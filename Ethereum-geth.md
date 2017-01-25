* [[How to setup private network]]
# How to setup private network
Step0. install `geth`
<pre>
$ sudo apt-get install software-properties-common
$ sudo add-apt-repository -y ppa:ethereum/ethereum
$ sudo apt-get update
$ sudo apt-get install ethereum
</pre>

Step1. launch a `node1` with private network id `12345`
<pre>
$ geth --fast --cache 512 --ipcpath ~/.ethereum/geth.ipc --networkid 12345 --port 60301 --rpcport 8101 --datadir ~/tmp  console 2>> ~/tmp/tmp.logconsole 2>> ~/tmp/tmp.log
</pre>

Step2. find out `node1` node url by using instruction `admin.nodeInfo.enode` in `geth` console mode

![result link](https://github.com/ivan0124/my-study/blob/master/image/blockchain_20170125_1.png)

Step3. launch a `node2` with private network id `12345`
<pre>
$ geth --fast --cache 512 --ipcpath ~/.ethereum/geth.ipc --networkid 12345 --port 60302 --rpcport 8102 --datadir ~/tmp  console 2>> ~/tmp/tmp.logconsole 2>> ~/tmp/tmp.log
</pre>

Step4. in `node2` console, use below instruction to connect to `node1` where IP is `172.22.212.119`, node url is from `Step2`
<pre>
$ admin.addPeer("enode://ffead9cb44660a484e276ea04975c41e8b73d2b273a5208b1acad66887b401a9c1a004f776145a337b9f25a2a711bbdf715f96c3f86e4483a246b9e0aa22e0e0@172.22.212.119:60301")
</pre>

![result link](https://github.com/ivan0124/my-study/blob/master/image/blockchain_20170125_2.png)

Step5. in `node2` console, use below instruction to disconnect from `node1` where IP is `172.22.212.119`, node url is from `Step2`
<pre>
$ admin.removePeer("enode://ffead9cb44660a484e276ea04975c41e8b73d2b273a5208b1acad66887b401a9c1a004f776145a337b9f25a2a711bbdf715f96c3f86e4483a246b9e0aa22e0e0@172.22.212.119:60301")
</pre>

Reference: 

https://github.com/ethereum/go-ethereum/wiki/Setting-up-private-network-or-local-cluster