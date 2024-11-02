# Overview
## Definition
- From https://kafka.apache.org/:
  - Apache Kafka is an open-source distributed event streaming platform. Kafka is a distributed system consisting of **servers** and **clients** that communicate via a high-performance [TCP network protocol](https://kafka.apache.org/protocol.html).
    - **Servers**: Kafka is run as a cluster of one or more servers that can span multiple datacenters or cloud regions.
    - **Clients**: They allow you to write distributed applications and microservices that read, write, and process streams of events in parallel, at scale, and in a fault-tolerant manner even in the case of network problems or machine failures.
- In easy way:
  - Kafka gets data from clients(producers), stores, and forwards it to other clients(consumers).
  - 🧐 It is too easy. Then why not just directly send data from provider to consumer?
    - --> To consume data as fast as the consumer wants.
    - --> To produce data and then consume in multiple different consumers.
    - --> To replay streaming data when needed.
    - --> To avoid message duplication or loss.
    - --> ... there should be other reason to use Kafka with advantages.

# Replication
# Partitioning
# Coordination
## with ZooKeeper
## with Raft
# Exactly-Once
# Mirroring
# Managing