## Data Model
  We implement a column-oriented "table", inspired by Cassandra.

## Communication
  We employ a custom RPC system with Kryo for serialization.
  How to implement `remote call` (which are blocking) and `send & receive` (which are asynchronous; JMS???)

## Protocol 

### Client-side methods

### Master-side methods

### Slave-side methods

using ReentrantReadWriteLock