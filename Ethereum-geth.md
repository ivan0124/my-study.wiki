* [[How to create first chain block]]
* [[Pre-Allocating Ether to Your Account]]
* [[How to setup private network]]

geth account new

In console to check compiler:
`eth.getCompilers()` 

personal.unlockAccount(address, "password")

personal.unlockAccount("0x0e245d60b84770a57e9c0a7e8d84926e44f90998", "ivan1943")

eth.sendTransaction({from:eth.accounts[0], to:eth.accounts[1], value: web3.toWei(0.05, "ether")})

eth.pendingTransactions

miner.start(1)

geth --mine --datadir="/home/ivan/tmp" -rpccorsdomain "*" --ipcapi "admin,eth,miner" --rpcapi "eth,web3" --etherbase "0x0e245d60b84770a57e9c0a7e8d84926e44f90998" --networkid 123457783 -nodiscover -maxpeers 5 --minerthreads 1 console

eth.getBlock("pending").transactions.length

eth.blockNumber

<pre>
var mining_threads = 1

function checkWork() {
    if (eth.getBlock("pending").transactions.length > 0) {
        if (eth.mining) return;
        console.log("== Pending transactions! Mining...");
        miner.start(mining_threads);
    } else {
        miner.stop(0);  // This param means nothing
        console.log("== No transactions! Mining stopped.");
    }
}

eth.filter("latest", function(err, block) { checkWork(); });
eth.filter("pending", function(err, block) { checkWork(); });

checkWork();
</pre>

geth --etherbase '0x32efe2982b8eea38b18127b693709cfa84f75628' --mine console 2>> geth.log

https://ethereum.gitbooks.io/frontier-guide/content/testing_contracts_and_transactions.html

http://hypernephelist.com/2016/05/30/deploying-a-private-Ethereum-blockchain.html
