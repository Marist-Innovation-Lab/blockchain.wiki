Cryptocurrency wallets have many security design features that protect users from malicious attacks on the network, operating system and code itself. The overwhelming single point of failure for a cryptocurrency wallet is the user's access to the cryptocurrency network: the user's private key. Storing private keys on centralized server systems has been explored extensively in the commercial industry as evinced by numerous patents and pieces of literature. Distributed systems have attempted to provide certain levels of security for tasks such as anonymous document sharing, but lack rigorous security requirements to be considered for key storage.

## Use Case

Users participating on a cryptocurrency network, such as Bitcoin, usually have a private key they entrust to a wallet to keep safe. If the private key is compromised in any way, e.g. by way of bugs, key-generation algorithm flaws, etc., the user ceases to maintain sole control of said private key. Users should have a way of registering a key with a decentralized, cryptographically secure and pseudonymous network of private key insurance nodes which know nothing of the fragments of keys they store. The system should integrate with the cryptocurrency network to publish compromised private keys so validating nodes can from this point on reject transactions signed with the exposed private key. Honest owners of compromised keys can then simultaneously request a new private key from the renewal system and publish the old, private key onto the cryptocurrency network, saving their accounts from eventual mass fraud.

## Requirements

The key renewal system should have the following properties (note: the word "key" refers to a private key. Any other sort of key, e.g. public, will be denoted explicitly):

 - The parties holding onto keys (or portions of them) must not be able to view their contents.
 - The key should not be active until the user determines a switch in keys (perhaps from a compromised key).
 - Compromised or otherwise invalidated keys should be publicly available to determine currently invalid but previously valid keys.
 - Attackers must not be able to replicate the behavior of a person who previously securely owned the private key.
 - It is assumed that honest, key-owning parties hold all keys in one vulnerable place.
 - The parties holding potential keys must be distributed and unaware of the full potentially renewed keys.
 - An entire network of colluding key-holders must not be able to derive the keys with the information they collectively have.
 - The computation required to switch keys and invalidate other ones should be minimal, e.g. a goal of `O(n)`.
 - Key depositors should not be required to switch keys based on:
   - a particular node used to set up the key insurance
   - a piece of personally identifying information other than the sole identity within the key switch system.
 - New public keys should be easily identifiable and linked to the previously valid public key.
 - There should be no public way to link a public key with a request for key renewal between the cryptocurrency and the key renewal system.
 - The key renewal system should process transactions faster than it takes to validate transactions within blocks on a cryptocurrency blockchain.

## Questions

 - Why not just generate a new key from the cryptocurrency network and send all the funds from the compromised account to the new one?
 - Why would the other entity be more secure than the existing system?
 - How does the user actually withdraw another key?

## Types of Vulnerabilities

Vulnerabilities within many cryptocurrency lie at its interfaces between its users and network.

1. __A hacker discovers your private key__. _Eventually inevitable if a key is vulnerable and user does nothing or is too slow_
   1. You're done, the hacker becomes indistinguishable from you on a cryptocurrency network.
   1. The time you're vulnerable but not exploited is non-existent. A hacker would not disclose the fact that she knows your private key.
   1. With your newly discovered private key, the hacker would sign a transaction from your account to hers for all your money.
1. __The key generation algorithm or implementation has a flaw.__ _Unlikely_
   1. All keys generated using this algorithm are potentially vulnerable, but some keys remain unexploited for a short time duration, `d`.
   1. During `d`, users with a vulnerable key are funds remaining quickly generate a secure key using a new, patched key generation algorithm. Then, they send all their funds from their account to their new, secure account.
1. __A wallet has a security vulnerability, potentially exposing private keys.__ _Likely_
   1. Similar to the flawed key generation, all keys stored in a such a wallet are potentially vulnerable but unexploited for a short time duration, `d`.
   1. During `d`, unexploited key owners create another key and store it in a different, secure wallet. Then, they transfer all their funds using the potentially exposed key to their secured wallet's account.

All vulnerabilities with a potential duration `d` end such a duration either when a hacker discovers a user's private key or when a user successfully secures her funds. Since `d` is usually a short, but unknown duration, expediency in transferring funds to a secure account is paramount. Bitcoin has a relatively slow transaction validation wait time of __ten minutes__ to append a transaction onto a block, and __an hour__ to be confident that the transaction is in accord with the entire rest of the network.

Hackers that exploit vulnerabilities attempt to minimize `d` in their favor for the most amount of vulnerable keys on the network, typically by automating their exploitation process. Requiring the user to employ manual fallback methods is cumbersome and slow compared to the hackers' automated exploitation techniques.

In an event of a public, known vulnerability where some vulnerability duration `d` exists, users should be able to automatically deploy a fallback at minimal cost.

## 1. Registration

How the user registers key insurance in conjunction with both the existing cryptocurrency and the new key renewal system.

## 2. Storage, Propagation, and Security

How the submitted request to reserve a key for a given user is actualized while meeting the stringent security requirements.

## 3. Access and Renewal

How the user requests access to her new key and invalidates the old one.