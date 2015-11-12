## Data Model
  We implement a column-oriented "table", inspired by Cassandra.

  At the master site, we support MVCC (multi-version concurrency control) by using [ConcurrentSkipListSet](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentSkipListSet.html) as the underlying data structure.

  Each slave site only maintains the *latest* versions for each data items it has ever seen (propagated from the master site). This data version is accessed under the protection of a [ReentrantReadWriteLock](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/locks/ReentrantReadWriteLock.html).

  Clients buffer all updates of a transaction until it is about to commit.

## RVSI Specification and Version Constraints
  The `abstract` class `AbstractRVSISpecification` represents the RVSI specification which is a part of transaction semantics. `AbstractRVSISpecification` consists of three types: `BVSpecification` for *backward view*, `FVSpecification` for *forward view*, and `SISpecification` for *snapshot view*. They all share a common data structure which is a map of `Set<CompoundKey>` (variables of interest) to `Integer` (bound).

## Communication
  For blocking, synchronous remote call, we use Java RMI.
  For non-blocking, asynchronous message sending and receiving, we use [HornetQ](http://hornetq.jboss.org/).

### Java RMI 
Java RMI is used for synchronous remote calls (e.g., `begin`, `read`, `write`, and `end` operations of transactions)

### HornetQ 
HornetQ (an implementation of JMS) is used for asynchronous messaging service (e.g., `propagate` and `receive`)


## Protocol 

### Client-side methods

### Master-side methods

### Slave-side methods

using ReentrantReadWriteLock