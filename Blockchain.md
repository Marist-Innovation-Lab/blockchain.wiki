# Toward a Robust Platform for General-Purpose Blockchains

## Introduction

Although the concept of a block chain was pioneered by Satoshi Nakomoto as part of the Bitcoin
system, the term "blockchain" has since taken on a more general meaning in the field of computer
science. Wikipedia summarizes a blockchain as "a distributed database that is used to maintain a
continuously growing list of records, called blocks." However, a blockchain possesses a variety of
useful characteristics. It will be instructive to attempt to formalize the definition of a "block
chain" along with various related concepts.

A blockchain is a kind of "Distributed Ledger," a.k.a. Distributed Ledger Technology (DLT). A distributed ledger is "a consensus of replicated, shared and synchronized digital data geographically spread across multiple sites, countries and/or insitutions" according to [blockchaintechnologies.com](http://www.blockchaintechnologies.com/blockchain-definition). A blockchain is to a distributed ledger as a square is to a rectangle. All blockchains are distributed ledgers, but not all distributed ledgers are blockchains.

## Definitions

A __block__ is an abstract data type comprising at least:

* data in the form of _merkle tree_ containing a group of valid transactions
* a reference to another block, called its predecessor or previous block
* a _cryptographic nonce_

A __block header__ is a record containing metadata used to [validate a block], including at least:

* the _root hash_ of the block's merkle tree
* the _block hash_ of the previous block
* the block's nonce

A __block hash__ is the hash of a block header.

Note: In theory, a block need not store the header data as a single subordinate structure, instead
storing the metadata severally. In practice, however, this is often convenient or architecturally
desirable.

A __transaction__ is an atomic operation representing an exchange of resources among parties.

Note: The precise data involved in a transaction depends entirely on the resources being exchanged,
the nature of the parties involves, and the economy within which the transactions take place. In
Bitcoin, the resource exchanged is digital currency, but in general could be almost anything that
can be encoded digitally.

An __economy__ is the system of rules used to manage transactions, specifically dictating:

* cryptographic rules
    - how transactions are grouped into blocks (e.g., by quantity, within some time interval, etc.)
    - hash function(s) used to hash transaction data, block headers, etc.
    - prescribed requirements for block hashes (e.g., Bitcoin imposes a ceiling on integer hashes)
* consensus rules
    - how transactions are validated (e.g., proof-of-work, BFT, etc.)
    - how trusted nodes are determined (for _consortium_ and _private_ blockchains)
    - [TODO what other consensus rules may be needed?]
* domain-specific business logic
    - incentive to participation (e.g., reward for mining a new block)
    - [TODO identify practical examples]

A __miner__ is a participant in an economy who "mines" a block by computing a nonce for the
block in accordance with the rules of the economy.

The __mining network__ for an economy comprises all _miners_ participating in that economy.

An __observer__ of the economy is a participant who can _verify_ whether transactions have been
accepted by the __mining network__, without fully checking the validity of each transaction. This
concept is present in the Simple Payment Verification first described by Satoshi.

A __proof__ is an element of a block that an __observer__ can use, in conjunction with the 
__block header__ to _verify_ the block whose header was present. This __proof__ is an indication
of some amount of computational work, e.g. CPU cycles, that a __miner__ performed in accordance
with the rules of the economy. Examples include, but are not limited to: _proof of work_, 
_proof of stake_, and _proof of space_.

Note: Bitcoin uses _proof of work_. The nonce, in conjunction with the block header, is used to
_verify_ the block to which the header belongs. A valid nonce proves a miner performed a
significant amount of computations, i.e. incrementing the nonce until finding a valid one.

Participants in an economy who disburse or receive resources through a given transaction are known
as __parties to the transaction__, or simply __interested parties__.

A __block chain__ is finite sequence of mined blocks representing a particular history of
transactions received by a miner.

__The blockchain__ of an economy is that particular block chain agreed by the miners according
to the consensus mechanism of the economy

The following characteristics of a blockchain follow naturally from the preceding defintions:

* Blocks are accepted into a chain only if they adhere to the economy's cryptographic rules.
* Accepted blocks are added to the chain in LIFO order.
* Exactly one block, known as the _genesis block_, does not have a predecessor.
    - there may be other unique properties of the genesis block, depending on the economy
* All blocks in the chain following the genesis block satisfy the following relations:
    - a block contains the hash of the immediately preceding block
    - the block hash adheres to the cryptographic rules of its economy
    - [TODO are there other common, generally applicable characteristics of all block chains?]

### Types of Blockchains ###

A __public blockchain__ allows anyone in the world to participate. Anyone can read and send transactions, as well as check if transactions are valid. Anyone can particiapte in the consensus process. Examples include: [Bitcoin](https://bitcoin.org/en/) and [Ethereum](https://www.ethereum.org/).

A __consortium blockchain__ uses predetermined trusted nodes for the consensus process. Anyone else may participate by sending and reading transactions, but those set of trusted nodes are the only nodes allowed to forge consensus and validate transactions. A quasi-example is [R3's Corda](https://www.corda.net/) (termed Distributed Ledger Technology rather than Blockchain).

A __fully private blockchain__ has "write permissions" bestowed by an organization or group of organizations. It is up to that organization to determine which 'outsiders' are allowed read access. An example is [Ripple](https://ripple.com/).

## Sources

* Nakomoto, Satoshi, ["Bitcoin: A Peer-to-Peer Electronic Cash System"](https://bitcoin.org/bitcoin.pdf), 2008.
* Antonopoulos, A., __Mastering Bitcoin__, O'Reilly Media 2014.
* ["Bitcoin Developer Guide"](https://bitcoin.org/en/developer-guide). Bitcoin.org. Last retrieved 2017-06-24.
* ["BitcoinWiki"](https://en.bitcoin.it/wiki). Last retrieved 2017-06-24.
* ["Blockchain"](https://en.wikipedia.org/wiki/Blockchain). Wikipedia.org. Last retrieved 2017-06-24.
* ["Blockchain at Berkeley: Workshop 1 - What is Blockchain?"](https://drive.google.com/file/d/0ByBe1QJVC-EJRUJqVWcyY2VNdlU/view) (PDF). Last retrieved 2017-06-26.
* ["Blockchain Technology Explained"](http://www.blockchaintechnologies.com/blockchain-definition). BlockchainTechnologies.com. Last retrieved 2017-06-26.
* ["BlockChain Technology: Beyond Bitcoin"](http://scet.berkeley.edu/wp-content/uploads/BlockchainPaper.pdf). Berkeley.edu. Last retrieved 2017-06-24.
* ["Cryptography and Protocols in Hyperledger Fabric"](https://www.zurich.ibm.com/~cca/talks/20170106-blockchain-rwc.pdf) (PDF). Last retrieved 2017-06-24.
* [MIT/Blockchain](http://web.mit.edu/Blockchain/). Last retrieved 2017-06-24.

* _TODO Add other references here, including to items in the docs folder of this repository!_
