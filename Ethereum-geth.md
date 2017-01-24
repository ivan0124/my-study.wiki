Step1. launch a node with private network id 12345
<pre>
geth --fast --cache 512 --ipcpath ~/.ethereum/geth.ipc --networkid 12345 --port 30302 --rpcport 8102 --datadir ~/tmp  console 2>> ~/tmp/tmp.log
</pre>

Step2. 

https://github.com/ethereum/go-ethereum/wiki/Setting-up-private-network-or-local-cluster