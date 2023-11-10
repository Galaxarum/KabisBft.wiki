## Introduction
Kabis is strategically structured to mirror the architectural framework of Apache Kafka, presenting an additional avenue for leveraging BFT-SMaRt to utilize heightened guarantees, albeit with an accompanying performance overhead. This arrangement grants clients the ability to tailor the desired system behavior either during deployment or at run-time, aligning it more closely with their distinct business prerequisites. The deliberate emulation of Kafka's architecture within Kabis is built to facilitate a seamless transition for users migrating from a Kafka environment to a Kabis setup, spanning diverse application scenarios.

## Channels
Kabis is structured as two autonomous communication channels, accessed through the _KabisProducers_ and _KabisConsumers_ APIs. This architectural configuration enables a clear demarcation of functionality within the framework.  The **Storage Channel**, built upon Kafka, serves as the main medium of communication. All messages, with both basic or extended guarantees, pass through the **Storage Channel**.

Conversely, the **Validation Channel**, while optional, provides an avenue to extended guarantees. In contrast to the **Storage Channel**, this channel only deals with _Secure Identifiers_ (SIDs), acquired through digital signatures. When utilizing the extended guarantees, each message corresponds to a SID.

