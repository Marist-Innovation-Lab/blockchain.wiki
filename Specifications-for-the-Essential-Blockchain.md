This is the specification for [[The Essential Blockchain]] implementation in Java. It uses terminology defined more precisely in that document.

# Goals

We aim to create a concrete implementation of the Essential Blockchain that allows SDK clients to create arbitrary _payloads_, enabling example applications such as the [[Human Fund]] and the Transcript Appraiser.

## Out of Scope Items

- SDK client specified hashing algorithms
- SDK client specified proofs (of work, storage, stake, burn)

## Specification

Essence | Implementation
-- | --
_permanent stasis_ | SHA 256 hashing algorithm
ordered blocks | linked list of blocks with ids
transaction storage | Merkle tree

## Transaction

Attribute | Reason | Type
-- | -- | --
_payload_ | essence | String
id | identify transactions in constant time | int

## Block

Attribute | Reason | Type
-- | -- | --
transactions | essence | Merkle Tree of Transactions
id | maintain order (essential) | int
nonce | mining | Nonce
hashcode | allows confirmation of _permanent stasis_ | Hashcode
previous block | maintain order (essential) | Block or Null

## Blockchain

Attribute | Reason | Type
-- | -- | --
current block | a pointer to the head of the linked list | Block