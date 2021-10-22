# But how does it all work?

## Basic Functioning
Luna is an alternative to conventional electronic payment methods, offering a decentralized and anonymous solution for carrying out transactions over the internet.

The transactions are validated by a distributed network of nodes. The data of the transactions are grouped inside blocks. The blocks are then mined by the nodes in the network and added to a chain of blocks containing the history of all the transactions that have taken place since the first transaction. Every block has a reference to the previous block in its composition, therefore creating a chain of references.

Digital wallets are identified by a 256-bit address. The currency is sent to the wallet whose address corresponds to the determined address inside the transaction data.

The transaction history is publically available to everyone. The integrity of the chain is ensured as long as the collective processing power of the legitimate nodes in the network is greater than the processing power of the malicious nodes.

## But, what exactly is the blockchain?

Blockchain is a distributed ledger that uses hash functions to provide a unique fingerprint of every transaction, recording and authenticating them. When each transaction is signed and verified as unique, it's sent to join a "block" of other transactions and becomes impossible to modify. These blocks together form the blockchain.

### How secure is the blockchain?

The blockchain is protected by the SHA-256 algorithm, the same level of security that banks, the military, and virtual private networks (VPNs) use to encrypt their systems. But unlike encryption, which can be decrypted, SHA hash functions provide a unique fingerprint for each transaction that cannot be reconstructed.

In other words, cryptography in blockchains is used to sign the data with a __unique, unbreakable identifier__ that other network participants can verify using the same cryptographic algorithm.

The blockchain also builds security by consensus. For it to be hacked, someone would need to take over 51% of Luna mining capabilities, which would be incredibly unlikely. 

## Does Luna use encryption?

No. Luna does not use encryption. It's called a cryptocurrency because its digital signature algorithm uses the same mathematical techniques used for a type of encryption based on elliptic curves. Luna uses the Elliptic Curve Digital Signature Algorithm ([ECDSA](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm)) with the elliptic curve secp256k1, not encryption. The implementation can be found [here](https://github.com/JoaoAJMatos/Luna/blob/main/util/index.js).