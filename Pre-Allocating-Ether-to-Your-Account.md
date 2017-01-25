- create new account
<pre>
$ geth --datadir="/home/ivan/tmp/chain_data" account new
</pre>

- get account address
<pre>
$ geth --datadir="/home/ivan/tmp/chain_data" account list
</pre>

 ![result link](https://github.com/ivan0124/my-study/blob/master/image/blockchain_20170125_3.png)

- Add the following command to your `CustomGenesis.json` file:
<pre>
"alloc":
{ 
    "0x26a27f054e0bbc2d47aa8043ca2d3c0b2c78166d":
    { "balance": "20000000000000000000" } 
}
</pre>