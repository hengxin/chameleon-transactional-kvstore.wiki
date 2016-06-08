## Data Model
  We implement a column-oriented "table", inspired by Cassandra.

  At the master site, we support MVCC (multi-version concurrency control) by using [ConcurrentSkipListSet](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentSkipListSet.html) as the underlying data structure.

  Each slave site only maintains the *latest* versions for each data items it has ever seen (propagated from the master site). This data version is accessed under the protection of a [ReentrantReadWriteLock](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/locks/ReentrantReadWriteLock.html).

  Clients buffer all updates of a transaction until it is about to commit.

## Data Partitioning
Data is partitioned among multiple masters (and is then replicated among each master and its slaves).

[ ] ***TODO:*** We plan to support a variety of partitioning strategies.

### Consistent Hashing

We use the [consistent hashing mechanism](https://github.com/google/guava/tree/65e6bd2efb54b9f6a94de0771db698cea8d2a1ca/guava/src/com/google/common/hash) implemented by [google/guava](https://github.com/google/guava).

## RVSI Specification and Version Constraints
  The `abstract` class `AbstractRVSISpecification` represents the RVSI specification which is a part of transaction semantics. `AbstractRVSISpecification` consists of three types: `BVSpecification` for *backward view*, `FVSpecification` for *forward view*, and `SISpecification` for *snapshot view*. They all share a common data structure which is a map of `Set<CompoundKey>` (variables of interest) to `Integer` (bound).

## Communication
  For blocking, synchronous remote call, we use Java RMI.
  For non-blocking, asynchronous message sending and receiving, we use [ActiveMQ](http://activemq.apache.org/).

### Java RMI 
Java RMI is used for synchronous remote calls (e.g., `begin`, `read`, `write`, and `end` operations of transactions)

### ActiveMQ
We use [ActiveMQ](http://activemq.apache.org/) (which is an implementation of JMS) for asynchronous messaging service (e.g., `propagate` and `receive`).

In our master-slave settings, the master is 