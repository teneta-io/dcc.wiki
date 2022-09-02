# Decentralized Cloud Consumer


Decentralized Cloud Consumers - users of the network, which are creating the Tasks for the TENETA network and pay for this task via decentralized cloud coins.

This service provides an opportunity to create the Task and post it into the TENETA.
Task - an entity that describes the work that should be done on the provider’s side.

***

State of the task:
1. New
2. Initialized
3. Running
4. Finished

***

### New task
```
Hash of task: {
  Virtual Machine Image IPFS-CID,
  Rent payment coins/hour,
  Rent budget coins,
  Created at timestamp,
  Expired at timestamp,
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
