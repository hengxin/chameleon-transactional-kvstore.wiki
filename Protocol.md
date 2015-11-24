# Overview

We separate the protocol for replication from that for partition.
 
## Protocol For Replication

### Client-side methods

### Master-side methods

#### Synchronization issues

For simplicity and modularity, We separate the synchronization issues about `start-commit-log` from those on the in-memory `table`, both maintained at the master side. 



### Slave-side methods

#### Synchronization issues

using ReentrantReadWriteLock

## Protocol For Partition