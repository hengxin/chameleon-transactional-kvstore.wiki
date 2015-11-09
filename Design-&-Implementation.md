## Data Model
  We implement a column-oriented "table", inspired by Cassandra.

## Communication
  For blocking, synchronous remote call, we use Java RMI.
  For non-blocking, asynchronous message sending and receiving, we use [HornetQ](http://hornetq.jboss.org/).

## Protocol 

### Client-side methods

### Master-side methods

### Slave-side methods

using ReentrantReadWriteLock