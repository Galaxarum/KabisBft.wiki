TODO: Add examples: how to use updateTopology, how to use consumer-groups

# Infrastracture setup
TODO: Kafka Clusters, Zookeeper, BFT, docker compose example

# Kabis Consumer
## Kabis Consumer API
TODO: Describe APIs, constructor, updateTopology, pull...
## Kabis Consumer Configuration
### **client.id** 
Unique integer identifier of the consumer. It's important since it's used by the KabisPartitionAssignor to assign partitions in a consistent way between replicas.
|   |   |
|---|---|
|__Type:__| string|
|__Default:__| "" |
|__Valid Values:__|  |
|__Importance:__| HIGH |

**bootstrap.servers**: A list of host/port pairs to establish the initial connection to the Kafka cluster. A semicolon must separate each Kafka Replica (;). Example with 2 Kafka Replicas with 4 Brokers for each replica: `bootstrap.servers=kafka_1_1:9092,kafka_1_2:9092,kafka_1_3:9092,kafka_1_4:9092;kafka_2_1:9092,kafka_2_2:9092,kafka_2_3:9092,kafka_2_4:9092`.
|   |   |
|---|---|
|__Type:__| list|
|__Default:__| "" |
|__Valid Values:__| non-null string |
|__Importance:__| HIGH |

**key.deserializer**: Deserializer class for key, as of now, only `org.apache.kafka.common.serialization.IntegerDeserializer` is supported.
|   |   |
|---|---|
|__Type:__| class|
|__Default:__| org.apache.kafka.common.serialization.IntegerDeserializer |
|__Valid Values:__|  |
|__Importance:__| HIGH |

**value.deserializer**: Deserializer class for value, as of now, only `kabis.storage.StringMessageWrapperDeserializer` is supported.
|   |   |
|---|---|
|__Type:__| class|
|__Default:__| kabis.storage.StringMessageWrapperDeserializer |
|__Valid Values:__|  |
|__Importance:__| HIGH |

**ordered.pulls**: Sets the validation channel to ordered invocations. It's set to true by default.
|   |   |
|---|---|
|__Type:__| boolean |
|__Default:__| true |
|__Valid Values:__|  |
|__Importance:__| MEDIUM |

**Consumer groups configuration**:
* **group.id**: The name of the consumer group as string.
* **partition.assignment.strategy**: Needs to be set to: `kabis.consumer.KabisPartitionAssignor`.
* **group.consumers.ids**: List of client ids of the consumers assigned to the same consumer group, list of comma-separated integers.

**Sample properties**
```
bootstrap.servers=kafka_1_1:9092,kafka_1_2:9092,kafka_1_3:9092,kafka_1_4:9092;\
kafka_2_1:9092,kafka_2_2:9092,kafka_2_3:9092,kafka_2_4:9092
group.id=ensure-group
partition.assignment.strategy=kabis.consumer.KabisPartitionAssignor
group.consumers.ids=2,3
session.timeout.ms=1800000
key.deserializer=org.apache.kafka.common.serialization.IntegerDeserializer
value.deserializer=kabis.storage.StringMessageWrapperDeserializer
auto.offset.reset=earliest
```

## Kabis Producer
### Kabis Producer API
### Kabis Producer Configuration
* **client.id**: Unique integer identifier of the producer, it also refers to its asymmetric key.
* **bootstrap.servers**: A list of host/port pairs to use for establishing the initial connection to the Kafka cluster. Each Kafka Replica must be separated by a semicolon (;). Example with 2 Kafka Replicas with 4 Brokers for each replica: `bootstrap.servers=kafka_1_1:9092,kafka_1_2:9092,kafka_1_3:9092,kafka_1_4:9092;kafka_2_1:9092,kafka_2_2:9092,kafka_2_3:9092,kafka_2_4:9092`.
* **key.serializer**: Should be set to: `org.apache.kafka.common.serialization.IntegerSerializer`.
* **value.serializer**: Should be set to: `kabis.storage.StringMessageWrapperSerializer`.
**Sample properties**
```
bootstrap.servers=kafka_1_1:9092,kafka_1_2:9092,kafka_1_3:9092,kafka_1_4:9092;\
kafka_2_1:9092,kafka_2_2:9092,kafka_2_3:9092,kafka_2_4:9092
key.serializer=org.apache.kafka.common.serialization.IntegerSerializer
value.serializer=kabis.storage.StringMessageWrapperSerializer
```