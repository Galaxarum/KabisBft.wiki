TODO: Add examples: how to use updateTopology, how to use consumer-groups

## Infrastracture setup
TODO: Kafka Clusters, Zookeeper, BFT, docker compose example

## Kabis Consumer
### Kabis Consumer API
TODO: Describe APIs, constructor, updateTopology, pull...
### Kabis Consumer Configuration
* **client.id**: Unique integer identifier of the consumer.
* **bootstrap.servers**: A list of host/port pairs to use for establishing the initial connection to the Kafka cluster. Each Kafka Replica must be separated by a semicolon (;). Example with 2 Kafka Replicas with 4 Brokers for each replica: `bootstrap.servers=kafka_1_1:9092,kafka_1_2:9092,kafka_1_3:9092,kafka_1_4:9092;kafka_2_1:9092,kafka_2_2:9092,kafka_2_3:9092,kafka_2_4:9092`.
* **key.deserializer**: Should be set to: `org.apache.kafka.common.serialization.IntegerDeserializer`.
* **value.deserializer**: Should be set to: `kabis.storage.StringMessageWrapperDeserializer`.
* **auto.offset.reset**: Should be set to: `earliest`.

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