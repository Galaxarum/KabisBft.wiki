TODO: Add examples: how to use updateTopology, how to use consumer-groups

# Infrastracture setup
TODO: Kafka Clusters, Zookeeper, BFT, docker compose example

# Kabis Consumer
## Kabis Consumer API

### ```KabisConsumer(Properties properties)```
Creates a new KabisConsumer instance, with the given properties. Check out [this](#kabis-consumer-configuration) for more information on the properties.

### ```subscribe(Collection<String> topics)```
Subscribes to a collection of topics.  
Topic subscriptions are not incremental. The given list will replace the current assignment (if there is one).

### ```unsubscribe()```
Unsubscribes from all the topics.

### ```updateTopology(Collection<String> validatedTopics)```
Updates the list of validated topics.
The update of the topology is not incremental. The given list will replace the current assignment (if there is one).

### ```poll(Duration duration)```
Polls for records, duration is the maximum time to block.

### ```close()```
Close the consumer, waiting for up to the default timeout of 30 seconds for any needed cleanup.

### ```close(Duration duration)```
Close the consumer, waiting for up to the specified timeout for any needed cleanup.

### ```getAssignedPartitions()```
Returns the list of assigned partitions to the consumer.

### Implementation example
```java
// Create the consumer and update the topology
Properties properties = readProperties();
KabisConsumer<Integer, String> consumer = new KabisConsumer<>(properties);
consumer.subscribe(TOPICS);
consumer.updateTopology(TOPICS);

// Read 100 records
while (i < 100) {
    ConsumerRecords<Integer, String> records = consumer.poll(POLL_TIMEOUT);
    for (ConsumerRecord<Integer, String> record : records) {
         i += 1;
         System.out.println("Received " + record.value());
    }
}

consumer.close();
```


## Kabis Consumer Configuration
Here's a list of the most important configuration properties needed by the Kabis Consumer, other [standard Kafka Consumer configurations](https://kafka.apache.org/documentation/#consumerconfigs) can still be added.
### client.id 
Unique integer identifier of the consumer. It's important since it's used by the KabisPartitionAssignor to assign partitions in a consistent way between replicas.
|   |   |
|---|---|
|__Type:__| string|
|__Default:__| "" |
|__Valid Values:__|  |
|__Importance:__| HIGH |

### bootstrap.servers
A list of host/port pairs to establish the initial connection to the Kafka cluster. A semicolon must separate each Kafka Replica (;).   
Example with 2 Kafka Replicas with 4 Brokers for each replica: `bootstrap.servers=kafka_1_1:9092,kafka_1_2:9092,kafka_1_3:9092,kafka_1_4:9092;kafka_2_1:9092,kafka_2_2:9092,kafka_2_3:9092,kafka_2_4:9092`.
|   |   |
|---|---|
|__Type:__| list|
|__Default:__| "" |
|__Valid Values:__| non-null string |
|__Importance:__| HIGH |

### key.deserializer
Deserializer class for key, as of now, only `org.apache.kafka.common.serialization.IntegerDeserializer` is supported.
|   |   |
|---|---|
|__Type:__| class|
|__Default:__| org.apache.kafka.common.serialization.IntegerDeserializer |
|__Valid Values:__|  |
|__Importance:__| HIGH |

### value.deserializer 
Deserializer class for value, as of now, only `kabis.storage.StringMessageWrapperDeserializer` is supported.
|   |   |
|---|---|
|__Type:__| class|
|__Default:__| kabis.storage.StringMessageWrapperDeserializer |
|__Valid Values:__|  |
|__Importance:__| HIGH |

### ordered.pulls
Sets the validation channel to ordered invocations.
|   |   |
|---|---|
|__Type:__| boolean |
|__Default:__| true |
|__Valid Values:__|  |
|__Importance:__| MEDIUM |

### Consumer groups configuration
Here's the list of properties needed to use the consumer groups, beware that Kabis supports **static consumer membership** by default, so the config `group.instance.id` is set automatically by the framework.
### group.id
A unique string that identifies the consumer group this consumer belongs to.
|   |   |
|---|---|
|__Type:__| string|
|__Default:__| null|
|__Valid Values:__|  |
|__Importance:__| HIGH|

### partition.assignment.strategy
A list of class names or class types, ordered by preference, of supported partition assignment strategies that the client will use to distribute partition ownership amongst consumer instances when group management is used. As of now, the only available option is: `kabis.consumer.KabisPartitionAssignor`
|   |   |
|---|---|
|__Type:__| list|
|__Default:__| kabis.consumer.KabisPartitionAssignor |
|__Valid Values:__| non-null string |
|__Importance:__| HIGH|

### group.consumers.ids
List of client ids of the consumers assigned to the same consumer group, list of comma-separated integers.
This is needed in order to manage the assignment of partitions to different consumers in the same consumer group.
Example: `group.consumers.ids=2,3`
|   |   |
|---|---|
|__Type:__| string |
|__Default:__| "" |
|__Valid Values:__|  |
|__Importance:__| HIGH|

**Sample properties**
```
bootstrap.servers=kafka_1_1:9092,kafka_1_2:9092,kafka_1_3:9092,kafka_1_4:9092;\
kafka_2_1:9092,kafka_2_2:9092,kafka_2_3:9092,kafka_2_4:9092
group.id=art-estate-group
partition.assignment.strategy=kabis.consumer.KabisPartitionAssignor
group.consumers.ids=2
session.timeout.ms=1800000
key.deserializer=org.apache.kafka.common.serialization.IntegerDeserializer
value.deserializer=kabis.storage.StringMessageWrapperDeserializer
ordered.pulls=true
```

## Kabis Producer
### Kabis Producer API
### ```KabisProducer(Properties properties)```
Creates a new KabisProducer instance, with the given properties. Check out [this](#kabis-producer-configuration) for more information on the properties.

### ```updateTopology(Collection<String> validatedTopics)```
Updates the list of validated topics. The update of the topology is not incremental. The given list will replace the current assignment (if there is one).

### ```push(ProducerRecord<K, V> record)```
Pushes a record to the Kafka cluster.

### ```flush()```
Flushes the producer. Invoking this method makes all buffered records immediately available to send (even if linger.ms is greater than 0) and blocks on the completion of the requests associated with these records.

### ```close()```
Close the producer, this method blocks until all previously sent requests are complete.

### ```close(Duration duration)```
Close the producer, this method waits up to timeout for the producer to complete the sending of all incomplete requests.

### Implementation example
```java
// Create the producer and update the topology
Properties properties = readProperties();
KabisProducer<Integer, String> producer = new KabisProducer<>(properties);
producer.updateTopology(TOPICS);

// Send 100 records
int partition = 0, key = 0;
for (int i = 0; i < 100; i++) {
    ProducerRecord<Integer, String> record = new ProducerRecord<>("my-topic", partition, key, "message");
    System.out.println("Sending " + record.value());
    producer.push(record);
}
producer.flush();

producer.close();
```

### Kabis Producer Configuration
Here's a list of the most important configuration properties needed by the Kabis Producer, other [standard Kafka Producer configurations](https://kafka.apache.org/documentation/#producerconfigs) can still be added.

### client.id 
Unique integer identifier of the consumer. It's important since it's used by the KabisPartitionAssignor to assign partitions in a consistent way between replicas.
|   |   |
|---|---|
|__Type:__| string|
|__Default:__| "" |
|__Valid Values:__|  |
|__Importance:__| HIGH |

### bootstrap.servers
A list of host/port pairs to establish the initial connection to the Kafka cluster. A semicolon must separate each Kafka Replica (;).   
Example with 2 Kafka Replicas with 4 Brokers for each replica: `bootstrap.servers=kafka_1_1:9092,kafka_1_2:9092,kafka_1_3:9092,kafka_1_4:9092;kafka_2_1:9092,kafka_2_2:9092,kafka_2_3:9092,kafka_2_4:9092`.
|   |   |
|---|---|
|__Type:__| list|
|__Default:__| "" |
|__Valid Values:__| non-null string |
|__Importance:__| HIGH |

### key.serializer 
Serializer class for key, as of now, only `org.apache.kafka.common.serialization.IntegerSerializer` is supported.
|   |   |
|---|---|
|__Type:__| class|
|__Default:__| org.apache.kafka.common.serialization.IntegerSerializer |
|__Valid Values:__|  |
|__Importance:__| HIGH |

### value.serializer
Serializer class for value, as of now, only `kabis.storage.StringMessageWrapperSerializer` is supported.
|   |   |
|---|---|
|__Type:__| class|
|__Default:__| kabis.storage.StringMessageWrapperSerializer |
|__Valid Values:__|  |
|__Importance:__| HIGH |

### ordered.pulls
Sets the validation channel to ordered invocations.
|   |   |
|---|---|
|__Type:__| boolean |
|__Default:__| true |
|__Valid Values:__|  |
|__Importance:__| MEDIUM |

**Sample properties**
```
bootstrap.servers=kafka_1_1:9092,kafka_1_2:9092,kafka_1_3:9092,kafka_1_4:9092;\
kafka_2_1:9092,kafka_2_2:9092,kafka_2_3:9092,kafka_2_4:9092
key.serializer=org.apache.kafka.common.serialization.IntegerSerializer
value.serializer=kabis.storage.StringMessageWrapperSerializer
ordered.pulls=true
```