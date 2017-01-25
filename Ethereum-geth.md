* [[How to create first chain block]]
* [[Pre-Allocating Ether to Your Account]]
* [[How to setup private network]]

personal.unlockAccount(address, "password")
personal.unlockAccount("0x26a27f054e0bbc2d47aa8043ca2d3c0b2c78166d", "ivan1943")
eth.sendTransaction({from:eth.accounts[0], to:eth.accounts[1], value: web3.toWei(0.05, "ether")})
eth.pendingTransactions