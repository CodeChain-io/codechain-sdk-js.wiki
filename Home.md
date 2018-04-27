# Basic Types

- U256
- H160, H256, H512
- Block
- Transaction (nonce, fee, action, networkId)
- SignedTransaction (Transaction, r, s, v)
- Action (type, data)
- AssetScheme

# Supported Methods

## Basic Methods

- ping: () => Promise\<string\>

## Chain Methods

- getBlockNumber() => Promise\<number\>
- getBlockHash(number) => Promise<\H256\>
- getBlock(number) => Promise\<Block\>
- getTransactions(H256) => Promise\<Transaction[]\>
- getTransactionInvoice(H256) => Promise\<Invoice\>
- sendSignedTransaction(SignedTransaction) => Promise\<number\>
- getBalance(address: H160) => Promise\<U256\>

## Network Methods

- connectTo(SocketAddr) => Promise\<?\>
- exchangeKey(SocketAddr) => Promise\<?\>

## Personal(?) Methods (Offline)

- sign(Bytes) => ?