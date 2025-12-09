# base48
My First Java App Interacting With Base RPC  I wanted to test Java integration with Base. Here’s a minimal example using web3j:
Web3j web3 = Web3j.build(new HttpService("https://mainnet.base.org"));
EthBlockNumber block = web3.ethBlockNumber().send();
System.out.println(block.getBlockNumber());
Very smooth experience — Base nodes respond fast.
