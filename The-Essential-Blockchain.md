This page take the terms __essence__ and __accidents__ from the [[Essence and Accidents]] page.

# The Essence of Blockchain Structures

__Transaction__
  - Contains a _payload_, which is an arbitrary piece of data.

__Block__
  - Contains many __transactions__.

__Blockchain__
  - An _append-only_ container for __blocks__
  - where blocks are ordered
  - and where each block, `b`, depends on the prior block, `b-1`, to __confirm__ `b`'s _permanent stasis_.

# Notes on Word Usage

_Permanent Stasis_
  - Another phrase for "unchanged state."

__Confirm__
  - To be able to confirm is to also be able to deny (in this case, whether or not a block's stasis is unchanged).
  - The connotation is that the blockchain looks to confirm _permanent stasis_, rather than often deny it, but will deny that stasis in the case above.

# FAQ

- Why isn't "immutable" anywhere in these definitions? My CTO told me Blockchain is "immutable".
  - A blockchain is not in any way immutable. One can treat blocks within a blockchain as immutable, because of the "confirmation" clause in the blockchain's definition. It is entirely possible for someone to mutate transactions within a block. The blockchain, though, "__confirms__ [a block's] _permanent stasis_." This means the blockchain can detect whether or not any transaction within a block has been changed. In essence, it can also __deny__ the block's permanent stasis, which is to __deny__ the stasis of the blocks that depend on it.