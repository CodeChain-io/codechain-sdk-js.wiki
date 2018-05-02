# Structs

- U256
- H160, H256, H512
- Block (header, transaction, ... )
- Transaction (nonce, fee, action, networkId)
- SignedTransaction (Transaction, r, s, v)
- Action
  - Noop
  - Payment
  - SetRegularKey
  - AssetMint
  - AssetTransfer
- ~~AssetScheme~~

# Supported Methods

## Basic Methods

* #### ping `() => Promise<string>`

Send a ping to codechain RPC server.

**Returns** a Promise that resolves with a string “pong”.

## Chain Methods

* #### getBlockNumber `() => Promise<number>`

Get latest block number.

**Returns** a Promise that resolves with a number.

* #### getBlockHash `(number) => Promise<H256>`

Get the hash of the block of given number.

**Returns** a Promise that resolves with a H256. 

* #### getBlock `(~~number~~ | H256) => Promise<Block>`

Get the block of given number or hash

**Returns** a Promise that resolves with a Block.

* #### ~~getTransaction~~ `(H256) => Promise<Transaction>`

Get the transaction of the given hash

**Returns** a Promise that resolves with a Transaction.

* #### ~~getTransactions~~ `(number | H256) => Promise<Transaction[]>`

Get the list of transaction in given block number or hash.

**Returns** a Promise that resolves with a list of Transaction.

* #### getTransactionInvoice `(H256, number) => Promise<Invoice>`

Get the invoice of given transaction hash. The second parameter indicates timeout that is to wait until the transaction is included to a block.

**Returns** a Promise that resolves with a Invoice.

* #### ~~getAssetScheme~~ `(address: H256) => Promise<AssetScheme>`

Get the AssetScheme of the given AssetScheme's address.

**Returns** a Promise that resolves with a AssetScheme.

* #### sendSignedTransaction `(SignedTransaction) => Promise<H256>`
* #### ~~getBalance~~ `(address: H160) => Promise<U256>`
* #### getNonce `(address: H160) => Promise<U256>`

## Network Methods

* #### ~~addNode~~ `(SocketAddr) => Promise<?>`
* #### ~~removeNode~~ `(SocketAddr) => Promise<?>`
* #### ~~exchangeKey~~ `(SocketAddr) => Promise<?>`

## Local Methods (Offline)

* #### ~~sign~~ `(private: H256) => ECDSASignature`
* #### ~~blake256~~ `(Buffer) => H256`


