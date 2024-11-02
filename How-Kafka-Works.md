# Overview
## Definition
### What does Kafka do
- From https://kafka.apache.org/:
  - Apache Kafka is an open-source distributed event streaming platform. Kafka is a distributed system consisting of **servers** and **clients** that communicate via a high-performance [TCP network protocol](https://kafka.apache.org/protocol.html).
    - **Servers**: Kafka is run as a cluster of one or more servers that can span multiple datacenters or cloud regions.
    - **Clients**: They allow you to write distributed applications and microservices that read, write, and process streams of events in parallel, at scale, and in a fault-tolerant manner even in the case of network problems or machine failures.
<img width="500" alt="image" src="https://github.com/user-attachments/assets/e01d966a-7827-4931-888f-2e689db0c6be">

- In easy words:
  - Kafka gets data from clients(producers), stores, and forwards it to other clients(consumers).
  - 🧐 It is so simple. Then why not just directly send data from provider to consumer? Why we should use Kafka in the middle of them?
    - --> To consume data as fast as the consumer wants.
    - --> To consume and produce data without knowing how many and who the each other is.
    - --> To consume same data by multiple different consumers.
    - --> To replay data when needed.
    - --> To avoid message duplication or loss.
    - --> ... and to take other advantages of Kafka.

<img width="550" alt="image" src="https://github.com/user-attachments/assets/d74b154b-42fa-47dd-aa8b-058741d82e91">

### Terms
All of definitions are from Apache Kafka document.
- An **event** records the fact that "something happened" in the world or in your business.
- **Producers** are those client applications that publish (write) events to Kafka, and **consumers** are those that subscribe to (read and process) these events.
- Events are organized and durably stored in **topics**
- Topics are **partitioned**, meaning a topic is spread over a number of "buckets" located on different Kafka brokers
# Partitioning



# Replication
# Coordination
## with ZooKeeper
## with Raft
# Exactly-Once
# Mirroring
# Managing