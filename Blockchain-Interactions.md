Initial ideas for the Essence SDK API
```java
Blockchain bc = new BlockChain();
bc.name = "Human Fund";
bc.hashAlgorithm = SHA256;
bc.miningDifficulty = 1;
bc.maxTransactionsPerBlock = 16;
bc.maxTransactionSizeInBytes = 16384;
bc.getProperties();
 > id                        : 1
 > created                   : 1498266159
 > name                      : "Human Fund"
 > hashAlgorithm             : SHA256
 > miningDifficulty          : 1
 > maxTransactionsPerBlock   : 16
 > maxTransactionSizeInBytes : 16384
 > anchorHash                : ABC123BABYYOUANDME
 > number of blocks          : 0

Block bl = new Block();
bl.getProperties();
 > hash          : null
 > id            : 0
 > created       : 1498266199
 > key words     : null
 > previous hash : null
 > nonce         : null
 > data          : null

Transaction t0 = new Transaction();
t0.payload = "+1000 from George Costanza";
t0.keywords = {"donation"};
t0.getProperties();
 > id        : 0
 > created   : 1498266210
 > key words : {"donation"}
 > payload   : "+1000 from George Costanza"
 
Transaction t1 = new Transaction();
t1.payload = "+2112 from Cosmo Kramer";
t1.keywords = {"donation"};

Transaction t2 = new Transaction();
t2.payload = "-500 to Vandelay Industries";
t2.keywords = {"distribution"};

bl.setTransactions({t0,t1,t2});
bl.previousHash = bc.getHashOfLastBlock(); // Returns anchorHash because this is the Genesis block.
bl.getProperties();
 > hash          : null
 > id            : 0
 > created       : 1498266199
 > key words     : {donation, distribution}
 > previous hash : ABC123BABYYOUANDME
 > nonce         : null
 > data          : Merkle tree with leaf nodes t0, t1, t2

bc.mine(bl);
bl.getProperties();
 > hash          : 007CANDYGIRL
 > id            : 0
 > created       : 1498266199
 > key words     : {donation, distribution}
 > previous hash : ABC123BABYYOUANDME
 > nonce         : 8675309
 > data          : Merkle tree with leaf nodes t0, t1, t2

bc.append(bl);
bc.getProperties();
 > id                        : 1
 > created                   : 1498266159
 > name                      : "Human Fund"
 > hashAlgorithm             : SHA256
 > miningDifficulty          : 1
 > maxTransactionsPerBlock   : 16
 > maxTransactionSizeInBytes : 16384
 > anchorHash                : ABC123BABYYOUANDME
 > number of blocks          : 1

Block bl = new Block();
bl.getProperties();
 > hash          : null
 > id            : 1
 > created       : 1498267012
 > key words     : null
 > previous hash : null
 > nonce         : null
 > data          : null

Transaction t0 = new Transaction();
t0.payload = "-400 to Uncle Leo";
t0.keywords = {"distribution"};
 
Transaction t1 = new Transaction();
t1.payload = "+256 from Elaine Benes";
t1.keywords = {"donation"};

bl.setTransactions({t0,t1});
bl.previousHash = bc.getHashOfLastBlock(); 
bl.getProperties();
 > hash          : null
 > id            : 1
 > created       : 1498267012
 > key words     : {donation, distribution}
 > previous hash : 007CANDYGIRL
 > nonce         : null
 > data          : Merkle tree with leaf nodes t0, t1
 
bc.mine(bl);
bl.getProperties();
 > hash          : 007IWANTYOUBACK
 > id            : 1
 > created       : 1498267012
 > key words     : {donation, distribution}
 > previous hash : 007CANDYGIRL
 > nonce         : 5150
 > data          : Merkle tree with leaf nodes t0, t1

bc.append(bl);
bc.getProperties();
 > id                        : 1
 > created                   : 1498266159
 > name                      : "Human Fund"
 > hashAlgorithm             : SHA256
 > miningDifficulty          : 1
 > maxTransactionsPerBlock   : 16
 > maxTransactionSizeInBytes : 16384
 > anchorHash                : ABC123BABYYOUANDME
 > number of blocks          : 2
```