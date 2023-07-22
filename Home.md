## What is Kabis?

**Kabis** is a platform for event-based communication that offers two independent communication channels accessible from *KabisProducers* and *KabisConsumers*. It closely resembles the architecture of [Apache Kafka](https://kafka.apache.org/) but introduces the capability to enforce [byzantine](https://en.wikipedia.org/wiki/Byzantine_fault) trust guarantees on a topic level, providing users with the flexibility to manage the trade-off between trust guarantees and performance according to their business requirements.

## What is Kabis for and What Problem does Kabis Solve?

The main problem that **Kabis** solves is the reliance on strict trust assumptions in existing event-based architectures. Many technologies in this domain assume that all processes in the system can be trusted. However, this assumption may not hold in real-world scenarios, where malicious attacks or failures can occur in a distributed environment.

By introducing the ability to enforce byzantine trust guarantees on specific topics, **Kabis** allows users to have stronger trust assurances in their communication system. This enhances the security and reliability of event-based communication by making the system more resilient against potential malicious actors or failures.

In summary, **Kabis** addresses the limitations of traditional event-based architectures by offering a platform that empowers users to customize the trust guarantees and performance trade-off for their specific business requirements, providing a more secure and reliable event-based communication solution.

## What Design Principles Underlie Kabis?

The design principles underlying Kabis include:

- **Mimicking Kafka Architecture**: Kabis closely resembles the architecture of [Apache Kafka](https://kafka.apache.org/), allowing for a smooth migration from a Kafka-based system to Kabis. This design decision aims to make it easier for users already familiar with Kafka to adopt Kabis.

- **Flexibility and Customizability**: Kabis provides users with the ability to manage the trade-off between trust guarantees and performance based on their specific business requirements. Users can choose which topics should require the trust guarantees provided by [BFT-SMaRt](https://github.com/bft-smart/library), allowing for customizable behavior at deploy-time or run-time.

- **Two Independent Communication Channels**: Kabis introduces two communication channels - the storage channel and the validation channel. The storage channel is used for basic communication with full event descriptions, while the validation channel is optional and contains *Secure Identifiers (SIDs)* obtained through digital signatures to provide extended trust guarantees without significantly increasing the bandwidth usage.

- **BFT-SMaRt Integration**: Kabis leverages [BFT-SMaRt](https://github.com/bft-smart/library), a system designed for event notification in a byzantine environment, to provide stronger functional guarantees. The integration of *BFT-SMaRt* optimizes its usage while preserving trust guarantees, enhancing the security of event-based communication.

- **Smooth Migration from Kafka**: By maintaining compatibility with Kafka's API and architecture, Kabis ensures that users can transition to Kabis without major disruptions, simplifying the adoption process for existing Kafka users.

Overall, Kabis is designed with the goal of offering a flexible, secure, and high-performance event-based communication platform, empowering users to tailor the system to their specific trust requirements and business needs.
