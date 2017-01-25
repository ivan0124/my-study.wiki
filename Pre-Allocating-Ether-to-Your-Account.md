Step1. create new account
<pre>
$ geth --datadir="/home/ivan/tmp/chain_data" account new
</pre>

Step2. get account address
<pre>
$ geth --datadir="/home/ivan/tmp/chain_data" account list
</pre>

 ![result link](https://github.com/ivan0124/my-study/blob/master/image/blockchain_20170125_3.png)

Step3. Add the following command to your `CustomGenesis.json` file:
<pre>
"alloc":
{ 
    "0x26a27f054e0bbc2d47aa8043ca2d3c0b2c78166d":
    { "balance": "20000000000000000000" } 
}
</pre>

- CustomGenesis.json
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
      "0x26a27f054e0bbc2d47aa8043ca2d3c0b2c78166d":
      { "balance": "20000000000000000000" }
    }
}
</pre>

Step4. create first block again: [[How to create first chain block]]

Step5. check account balance
<pre>
> primary = eth.accounts[0];
> balance = web3.fromWei(eth.getBalance(primary), "ether");
</pre>

 ![result link](https://github.com/ivan0124/my-study/blob/master/image/blockchain_20170125_4.png)