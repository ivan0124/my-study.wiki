Step1. run private network
<pre>
geth --fast --cache 512 --ipcpath ~/.ethereum/geth.ipc --networkid 12345 --port 30302 --rpcport 8102 --datadir ~/tmp  console 2>> ~/tmp/tmp.log
</pre>