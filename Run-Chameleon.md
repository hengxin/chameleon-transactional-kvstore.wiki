# Prerequisites

## JMS

A master communicates with (to) its slaves through [ActiveMQ](http://activemq.apache.org/).

Start activemq by [`./activemq start`](http://activemq.apache.org/getting-started.html#GettingStarted-StartingActiveMQStartingActiveMQ).

## Site `.properties` file
Before starting `Chameleon`, the users should provide each site with a configuration file of .properties type. The properties file aims to 

# Run `Chameleon`

The start of `Chameleon` consists of three steps, *in order of*

- Start the storage nodes first. Specifically,
  - start the slaves first
  - start the master
- Start the clients.