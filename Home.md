# Decentralized Cloud Consumer
## Mission
To decentralize Cloud Computing.
Provide an opportunity to run **own WEB** (_and not only WEB_) **project** without any centralized restriction, such as censorship, government regulation, etc. Move the entire Internet to "Stage 3" (Web3).
## Goal
Run any complexity, any performance infrastructure with any customized software, anywhere for anyone at an affordable cost.
***
## Decentralized Cloud Consumers (DCC)
Decentralized Cloud Consumers (DCC) - users of the network, which are creating the Tasks for the TENETA network and pay for this task via decentralized cloud coins.

[DCC](https://github.com/teneta-io/dcc/wiki#decentralized-cloud-consumers-dcc) service provides an opportunity to create the Task and post it into the TENETA.
Task - an entity that describes the work that should be done on the provider’s side.

Decentralized Cloud Consumer should have a key pair:
- Public key
- Private key

A Public key is a Wallet address of the [DCC](https://github.com/teneta-io/dcc/wiki#decentralized-cloud-consumers-dcc).
A Private key - is the key to the wallet. Any write operation with the wallet is the transaction and can be done with a Private key only.

A Private key is used to sign the acts of [DCC](https://github.com/teneta-io/dcc/wiki#decentralized-cloud-consumers-dcc). A Public key is used to verify the signature. It's needed to verify the owner of the act.

***

States of the task:
1. New
2. Initialized
3. Running
4. Finished

***
## Task roadmap:
### New task
```
Hash of task: {
  Virtual Machine Image IPFS-CID,
  Rent payment coins/hour,
  Rent budget coins,
  Created at Timestamp,
  Expired at Timestamp,
  Requirements: {
    CPU requirements,
    RAM requirements,
    Storage requirements,
    Network requirements,
    GPU requirements,
    Cloud-init script: {
      Type: body|link,
      Value
    }
  },
  Decentralized Cloud Consumer signature
}
```
### Initialized task
```
Hash of task: {
  Virtual Machine Image IPFS-CID,
  Rent payment coins/hour,
  Rent budget coins,
  Created at Timestamp,
  Expired at Timestamp,
  Requirements: {
    CPU requirements,
    RAM requirements,
    Storage requirements,
    Network requirements,
    GPU requirements,
    Cloud-init script: {
      Type: body|link,
      Value
    }
  },
  Decentralized Cloud Consumer signature,
  Decentralized Cloud Provider : {
	      Decentralized Cloud Provider public key,
	      Timestamp,
	      Decentralized Cloud Provider signature
      }
}
```

### Running task
```
Hash of task: {
  Virtual Machine Image IPFS-CID,
  Rent payment coins/hour,
  Rent budget coins,
  Created at Timestamp,
  Expired at Timestamp,
  Requirements: {
    CPU requirements,
    RAM requirements,
    Storage requirements,
    Network requirements,
    GPU requirements,
    Cloud-init script: {
      Type: body|link,
      Value
    }
  },
  Decentralized Cloud Consumer signature,
  Decentralized Cloud Provider : {
	      Decentralized Cloud Provider public key,
	      Timestamp,
	      Decentralized Cloud Provider signature
      },
  Health Check service : {
    Health Checker service Public key,
    Timestamp,
    Decentralized Cloud Provider signature
  }
}
```
### Finished task
```
Hash of task: {
  Virtual Machine Image IPFS-CID,
  Rent payment coins/hour,
  Rent budget coins,
  Created at Timestamp,
  Expired at Timestamp,
  Requirements: {
    CPU requirements,
    RAM requirements,
    Storage requirements,
    Network requirements,
    GPU requirements,
    Cloud-init script: {
      Type: body|link,
      Value
    }
  },
  Decentralized Cloud Consumer signature,
  Decentralized Cloud Provider : {
	      Decentralized Cloud Provider public key,
	      Timestamp,
	      Decentralized Cloud Provider signature
      },
  Health Check service : {
    Health Checker service Public key,
    Timestamp,
    Decentralized Cloud Provider signature
  },
  Finished : {
    Reason : Rent Budget ended | VM shut down itself
    Time stamp,
    Decentralized Cloud Provider signature
  }
}
```
