- generate chain block data in `/home/ivan/tmp/chain_data` by using `CustomGenesis.json`
<pre>
$ geth --datadir="/home/ivan/tmp/chain_data" init ./CustomGenesis.json
</pre>

* CustomGensis.json
<pre>
{
    "nonce": "0x0000000000000042",
    "timestamp": "0x0",
    "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "extraData": "0x0",
    "gasLimit": "0x8000000",
    "difficulty": "0x400",
    "mixhash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "coinbase": "0x3333333333333333333333333333333333333333",
    "alloc": {
    }
}
</pre>