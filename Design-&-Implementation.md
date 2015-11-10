## Data Model
  We implement a column-oriented "table", inspired by Cassandra.

  At the master site, we support MVCC (multi-version concurrency control) by using [ConcurrentSkipListMap](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentSkipListMap.html) as the underlying data structure.

## Communication
  For blocking, synchronous remote call, we use Java RMI.
  For non-blocking, asynchronous message sending and receiving, we use [HornetQ](http://hornetq.jboss.org/).

## Protocol 

### Client-side methods

### Master-side methods

### Slave-side methods

using ReentrantReadWriteLock