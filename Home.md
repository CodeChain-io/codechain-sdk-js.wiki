# Basic Types

1. Block
...

2. Transaction
...

3. AssetScheme
...

4. Asset
...


# Supported Methods

## Basic Methods

- ping: () => Promise\<string\>

## Chain Methods

- getBlockNumber: () => Promise\<number\>
- getBlock: (blockNumber: number) => Promise\<Block\>
- getTransactions: (blockHash: H256) => Promise\<Transaction[]\>
- sendSignedTransaction: () => Promise\<number\>

## Network Methods

- connectTo: (SocketAddr) => Promise\<?\>
- exchangeKey: (SocketAddr) => Promise\<?\>

## Personal(?) Methods (Offline)

- sign
- recover