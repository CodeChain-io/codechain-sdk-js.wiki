# Basic Types

- U256
- H160, H256, H512
- Block
- Transaction
- Action
- AssetScheme


# Supported Methods

## Basic Methods

- ping: () => Promise\<string\>

## Chain Methods

- getBlockNumber: () => Promise\<number\>
- getBlock: (blockNumber: number) => Promise\<Block\>
- getTransactions: (blockHash: H256) => Promise\<Transaction[]\>
- sendSignedTransaction: () => Promise\<number\>
- getBalance: (Address: H160) => Promise\<U256\>

## Network Methods

- connectTo: (SocketAddr) => Promise\<?\>
- exchangeKey: (SocketAddr) => Promise\<?\>

## Personal(?) Methods (Offline)

- sign
- recover