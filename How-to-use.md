# Infrastracture setup
To use Kabis, at least 2 Kafka Replicas must be provided with a cluster of KabisServiceReplicas.  
Here's an example of a Docker Compose file that guarantees a fault tolerance to a maximum of _FB=1_ byzantine failures or _FC=3_ crash failures.
```yaml
version: "3.8"

networks:
  kafka-network:
    driver: bridge
  bft-network:
    driver: bridge

services:
  #Bft service replicas
  bft-1:
    image: "${DOCKERHUB_USERNAME}/kabis-service-replica:latest"
    networks:
      - bft-network
    environment:
      - ID=0
  bft-2:
    image: "${DOCKERHUB_USERNAME}/kabis-service-replica:latest"
    networks:
      - bft-network
    environment:
      - ID=1
  bft-3:
    image: "${DOCKERHUB_USERNAME}/kabis-service-replica:latest"
    networks:
      - bft-network
    environment:
      - ID=2
  bft-4:
    image: "${DOCKERHUB_USERNAME}/kabis-service-replica:latest"
    networks:
      - bft-network
    environment:
      - ID=3

  #First kafka replica
  zookeeper-1-1:
    image: "bitnami/zookeeper:3.8.2"
    networks:
      - kafka-network
    depends_on:
      - "bft-1"
      - "bft-2"
      - "bft-3"
      - "bft-4"
    environment:
      - ALLOW_ANONYMOUS_LOGIN=yes
      - ZOO_SERVER_ID=1
      - ZOO_SERVERS=0.0.0.0:2888:3888,zookeeper-1-2:2888:3888,zookeeper-1-3:2888:3888,zookeeper-1-4:2888:3888
  zookeeper-1-2:
    image: "bitnami/zookeeper:3.8.2"
    networks:
      - kafka-network
    depends_on:
      - "bft-1"
      - "bft-2"
      - "bft-3"
      - "bft-4"
    environment:
      - ALLOW_ANONYMOUS_LOGIN=yes
      - ZOO_SERVER_ID=2
      - ZOO_SERVERS=zookeeper-1-1:2888:3888,0.0.0.0:2888:3888,zookeeper-1-3:2888:3888,zookeeper-1-4:2888:3888
  zookeeper-1-3:
    image: "bitnami/zookeeper:3.8.2"
    networks:
      - kafka-network
    depends_on:
      - "bft-1"
      - "bft-2"
      - "bft-3"
      - "bft-4"
    environment:
      - ALLOW_ANONYMOUS_LOGIN=yes
      - ZOO_SERVER_ID=3
      - ZOO_SERVERS=zookeeper-1-1:2888:3888,zookeeper-1-2:2888:3888,0.0.0.0:2888:3888,zookeeper-1-4:2888:3888
  zookeeper-1-4:
    image: "bitnami/zookeeper:3.8.2"
    networks:
      - kafka-network
    depends_on:
      - "bft-1"
      - "bft-2"
      - "bft-3"
      - "bft-4"
    environment:
      - ALLOW_ANONYMOUS_LOGIN=yes
      - ZOO_SERVER_ID=4
      - ZOO_SERVERS=zookeeper-1-1:2888:3888,zookeeper-1-2:2888:3888,zookeeper-1-3:2888:3888,0.0.0.0:2888:3888

  kafka_1_1:
    image: "bitnami/kafka:3.5.1"
    networks:
      - kafka-network
    depends_on:
      - "zookeeper-1-1"
      - "zookeeper-1-2"
      - "zookeeper-1-3"
      - "zookeeper-1-4"
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper-1-1:2181,zookeeper-1-2:2181,zookeeper-1-3:2181,zookeeper-1-4:2181
      - KAFKA_CFG_BROKER_ID=1
      - KAFKA_ZOOKEEPER_PROTOCOL=PLAINTEXT
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=PLAINTEXT
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka_1_1:9092
  kafka_1_2:
    image: "bitnami/kafka:3.5.1"
    networks:
      - kafka-network
    depends_on:
      - "zookeeper-1-1"
      - "zookeeper-1-2"
      - "zookeeper-1-3"
      - "zookeeper-1-4"
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper-1-1:2181,zookeeper-1-2:2181,zookeeper-1-3:2181,zookeeper-1-4:2181
      - KAFKA_CFG_BROKER_ID=2
      - KAFKA_ZOOKEEPER_PROTOCOL=PLAINTEXT
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=PLAINTEXT
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka_1_2:9092
  kafka_1_3:
    image: "bitnami/kafka:3.5.1"
    networks:
      - kafka-network
    depends_on:
      - "zookeeper-1-1"
      - "zookeeper-1-2"
      - "zookeeper-1-3"
      - "zookeeper-1-4"
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper-1-1:2181,zookeeper-1-2:2181,zookeeper-1-3:2181,zookeeper-1-4:2181
      - KAFKA_CFG_BROKER_ID=3
      - KAFKA_ZOOKEEPER_PROTOCOL=PLAINTEXT
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=PLAINTEXT
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka_1_3:9092
  kafka_1_4:
    image: "bitnami/kafka:3.5.1"
    networks:
      - kafka-network
    depends_on:
      - "zookeeper-1-1"
      - "zookeeper-1-2"
      - "zookeeper-1-3"
      - "zookeeper-1-4"
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper-1-1:2181,zookeeper-1-2:2181,zookeeper-1-3:2181,zookeeper-1-4:2181
      - KAFKA_CFG_BROKER_ID=4
      - KAFKA_ZOOKEEPER_PROTOCOL=PLAINTEXT
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=PLAINTEXT
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka_1_4:9092

  #Second kafka replica
  zookeeper-2-1:
    image: "bitnami/zookeeper:3.8.2"
    networks:
      - kafka-network
    depends_on:
      - "bft-1"
      - "bft-2"
      - "bft-3"
      - "bft-4"
    environment:
      - ALLOW_ANONYMOUS_LOGIN=yes
      - ZOO_SERVER_ID=1
      - ZOO_SERVERS=0.0.0.0:2888:3888,zookeeper-2-2:2888:3888,zookeeper-2-3:2888:3888,zookeeper-2-4:2888:3888
  zookeeper-2-2:
    image: "bitnami/zookeeper:3.8.2"
    networks:
      - kafka-network
    depends_on:
      - "bft-1"
      - "bft-2"
      - "bft-3"
      - "bft-4"
    environment:
      - ALLOW_ANONYMOUS_LOGIN=yes
      - ZOO_SERVER_ID=2
      - ZOO_SERVERS=zookeeper-2-1:2888:3888,0.0.0.0:2888:3888,zookeeper-2-3:2888:3888,zookeeper-2-4:2888:3888
  zookeeper-2-3:
    image: "bitnami/zookeeper:3.8.2"
    networks:
      - kafka-network
    depends_on:
      - "bft-1"
      - "bft-2"
      - "bft-3"
      - "bft-4"
    environment:
      - ALLOW_ANONYMOUS_LOGIN=yes
      - ZOO_SERVER_ID=3
      - ZOO_SERVERS=zookeeper-2-1:2888:3888,zookeeper-2-2:2888:3888,0.0.0.0:2888:3888,zookeeper-2-4:2888:3888
  zookeeper-2-4:
    image: "bitnami/zookeeper:3.8.2"
    networks:
      - kafka-network
    depends_on:
      - "bft-1"
      - "bft-2"
      - "bft-3"
      - "bft-4"
    environment:
      - ALLOW_ANONYMOUS_LOGIN=yes
      - ZOO_SERVER_ID=4
      - ZOO_SERVERS=zookeeper-2-1:2888:3888,zookeeper-2-2:2888:3888,zookeeper-2-3:2888:3888,0.0.0.0:2888:3888

  kafka_2_1:
    image: "bitnami/kafka:3.5.1"
    networks:
      - kafka-network
    depends_on:
      - "zookeeper-2-1"
      - "zookeeper-2-2"
      - "zookeeper-2-3"
      - "zookeeper-2-4"
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper-2-1:2181,zookeeper-2-2:2181,zookeeper-2-3:2181,zookeeper-2-4:2181
      - KAFKA_CFG_BROKER_ID=1
      - KAFKA_ZOOKEEPER_PROTOCOL=PLAINTEXT
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=PLAINTEXT
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka_2_1:9092
  kafka_2_2:
    image: "bitnami/kafka:3.5.1"
    networks:
      - kafka-network
    depends_on:
      - "zookeeper-2-1"
      - "zookeeper-2-2"
      - "zookeeper-2-3"
      - "zookeeper-2-4"
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper-2-1:2181,zookeeper-2-2:2181,zookeeper-2-3:2181,zookeeper-2-4:2181
      - KAFKA_CFG_BROKER_ID=2
      - KAFKA_ZOOKEEPER_PROTOCOL=PLAINTEXT
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=PLAINTEXT
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka_2_2:9092
  kafka_2_3:
    image: "bitnami/kafka:3.5.1"
    networks:
      - kafka-network
    depends_on:
      - "zookeeper-2-1"
      - "zookeeper-2-2"
      - "zookeeper-2-3"
      - "zookeeper-2-4"
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper-2-1:2181,zookeeper-2-2:2181,zookeeper-2-3:2181,zookeeper-2-4:2181
      - KAFKA_CFG_BROKER_ID=3
      - KAFKA_ZOOKEEPER_PROTOCOL=PLAINTEXT
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=PLAINTEXT
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka_2_3:9092
  kafka_2_4:
    image: "bitnami/kafka:3.5.1"
    networks:
      - kafka-network
    depends_on:
      - "zookeeper-2-1"
      - "zookeeper-2-2"
      - "zookeeper-2-3"
      - "zookeeper-2-4"
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper-2-1:2181,zookeeper-2-2:2181,zookeeper-2-3:2181,zookeeper-2-4:2181
      - KAFKA_CFG_BROKER_ID=4
      - KAFKA_ZOOKEEPER_PROTOCOL=PLAINTEXT
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=PLAINTEXT
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka_2_4:9092

  init-kafka:
    image: "confluentinc/cp-kafka:6.1.1"
    networks:
      - kafka-network
    depends_on:
      - "kafka_1_1"
      - "kafka_1_2"
      - "kafka_1_3"
      - "kafka_1_4"
      - "kafka_2_1"
      - "kafka_2_2"
      - "kafka_2_3"
      - "kafka_2_4"
    entrypoint: [ '/bin/sh', '-c' ]
    command: |
      "# blocks until kafka is reachable
      echo -e 'INIT first kafka replica with $NUM_EXHIBITIONS partitions'
      kafka-topics --bootstrap-server kafka_1_1:9092 --list
      echo -e 'Creating kafka topics'
      kafka-topics --bootstrap-server kafka_1_1:9092 --create --if-not-exists --topic ART-EXHIBITION --replication-factor 1 --partitions $NUM_EXHIBITIONS

      echo -e 'Successfully created the following topics:'
      kafka-topics --bootstrap-server kafka_1_1:9092 --list

      # blocks until kafka is reachable
      echo -e 'INIT second kafka replica with $NUM_EXHIBITIONS partitions'
      kafka-topics --bootstrap-server kafka_2_1:9092 --list
      echo -e 'Creating kafka topics'
      kafka-topics --bootstrap-server kafka_2_1:9092 --create --if-not-exists --topic ART-EXHIBITION --replication-factor 1 --partitions $NUM_EXHIBITIONS

      echo -e 'Successfully created the following topics:'
      kafka-topics --bootstrap-server kafka_2_1:9092 --list"

  #Clients
  safe-sense:
    image: "${DOCKERHUB_USERNAME}/safe-sense:latest"
    networks:
      - kafka-network
      - bft-network
    depends_on:
      - "init-kafka"
    environment:
      - CLIENT_ID=0
      - NUM_EXHIBITIONS=$NUM_EXHIBITIONS
      - NUM_TRUE_ALARMS=$NUM_TRUE_ALARMS
      - NUM_FALSE_ALARMS=$NUM_FALSE_ALARMS
    volumes:
      - ./results/safe-sense:/usr/kabis/result
  safe-corp:
    image: "${DOCKERHUB_USERNAME}/safe-corp:latest"
    networks:
      - kafka-network
      - bft-network
    depends_on:
      - "init-kafka"
    environment:
      - CLIENT_ID=1
      - NUM_EXHIBITIONS=$NUM_EXHIBITIONS
      - NUM_TRUE_ALARMS=$NUM_TRUE_ALARMS
      - NUM_FALSE_ALARMS=$NUM_FALSE_ALARMS
      - NUM_UNCAUGHT_BREACHES=$NUM_UNCAUGHT_BREACHES
    volumes:
      - ./results/safe-corp:/usr/kabis/result
  art-estate:
    image: "${DOCKERHUB_USERNAME}/art-estate:latest"
    networks:
      - kafka-network
      - bft-network
    depends_on:
      - "init-kafka"
    environment:
      - CLIENT_ID=2
      - NUM_EXHIBITIONS=$NUM_EXHIBITIONS
      - NUM_TRUE_ALARMS=$NUM_TRUE_ALARMS
      - NUM_FALSE_ALARMS=$NUM_FALSE_ALARMS
      - NUM_UNCAUGHT_BREACHES=$NUM_UNCAUGHT_BREACHES
    volumes:
      - ./results/art-estate:/usr/kabis/result
  ensure:
    image: "${DOCKERHUB_USERNAME}/ensure:latest"
    networks:
      - kafka-network
      - bft-network
    depends_on:
      - "init-kafka"
    environment:
      - CLIENT_ID=3
      - NUM_EXHIBITIONS=$NUM_EXHIBITIONS
      - NUM_TRUE_ALARMS=$NUM_TRUE_ALARMS
      - NUM_FALSE_ALARMS=$NUM_FALSE_ALARMS
      - NUM_UNCAUGHT_BREACHES=$NUM_UNCAUGHT_BREACHES
    volumes:
      - ./results/ensure:/usr/kabis/result
```

# Kabis Consumer
## Kabis Consumer API

### ```KabisConsumer(Properties properties)```
Creates a new KabisConsumer instance, with the given properties. Check out [this](#kabis-consumer-configuration) for more information on the properties.

### ```subscribe(Collection<String> topics)```
Subscribes to a collection of topics.  
Topic Subscriptions are not incremental. The given list will replace the current assignment (if there is one).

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
Unique integer identifier of the consumer. It's important since it's used by the KabisPartitionAssignor to assign partitions consistently between replicas.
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
This is needed to manage the assignment of partitions to different consumers in the same consumer group.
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
Unique integer identifier of the consumer. It's important since it's used by the KabisPartitionAssignor to assign partitions consistently between replicas. It's also used to load asymmetric keys to sign the identifiers of the messages.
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