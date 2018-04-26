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

- ping: () => Promise<String>

## Chain Methods

- getBlockNumber: () => Promise<number>
- getBlock: (blockNumber: number) => Promise<Block>
- getTransactions: () => Promise<Transaction[]>
- sendSignedTransaction: () => Promise<number>

## Personal(?) Methods (Offline)

- sign
- ...