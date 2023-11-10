## Introduction
Kabis is strategically structured to mirror the architectural framework of [Apache Kafka](https://kafka.apache.org/), presenting an additional avenue for leveraging [BFT-SMaRt](https://github.com/bft-smart/library) to utilize heightened guarantees, albeit with an accompanying performance overhead. This arrangement grants clients the ability to tailor the desired system behavior either during deployment or at run-time, aligning it more closely with their distinct business prerequisites. The deliberate emulation of Kafka's architecture within Kabis is built to facilitate a seamless transition for users migrating from a Kafka environment to a Kabis setup, spanning diverse application scenarios.

**More details can be found in the thesis related to Kabis**:
1. [Kabis: a platform for event-based communication with configurable trade-off between trust guarantees and performance - Matteo Secco](https://hdl.handle.net/10589/197654)
2. [Enhancing Kabis: Introducing consumer groups for an improved load-balancing performance - Mattia Redaelli, Rizzoglio Flavio](https://hdl.handle.net/10589/210594)

## Guarantees
Kabis can offer two different sets of guarantees, based on the user’s preference.  
The _basic guarantees_ that Kabis offers are the same guarantees offered by Kafka which are: 
* Exactly once semantics
* FIFO order on partition level
* Total order on a partition level
* Crash fault tolerance. 

However, as evident from this list, Kabis does not provide Byzantine fault tolerance with this level of guarantee. If the user requires Byzantine fault tolerance, it must utilize the extended guarantees.  
The _extended set of guarantees_ that Kabis provides is the following: 
* Byzantine fault tolerance
* Non-repudiation
* Global total order. 

## Channels
Kabis is structured as two autonomous communication channels, accessed through the _KabisProducers_ and _KabisConsumers_ APIs. This architectural configuration enables a clear demarcation of functionality within the framework.  The **Storage Channel**, built upon Kafka, serves as the main medium of communication. All messages, with both basic or extended guarantees, pass through the **Storage Channel**.

Conversely, the **Validation Channel**, while optional, provides an avenue to extended guarantees. In contrast to the **Storage Channel**, this channel only deals with _Secure Identifiers_ (SIDs), acquired through digital signatures. When utilizing the extended guarantees, each message corresponds to a SID.

## Consumer Groups
TODO: How consumer groups scalability is achieved in Kabis?

## Flow
TODO: Example of the logic and path of a message, from the producer to the consumer