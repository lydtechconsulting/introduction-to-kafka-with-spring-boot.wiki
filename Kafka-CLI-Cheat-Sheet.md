
General Kafka CLI Commands

A quick reference for those commands covered in the course and a few more...

## Kafka Server

Initialise (KRaft)

`KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"`

`bin/kafka-storage.sh format -t $KAFKA_CLUSTER_ID -c config/Kraft/server.properties`

### Start

`bin/kafka-server-start.sh config/kraft/server.properties`


### Stop (Clean shutdown)

`bin/kafka-server-stop.sh`


## CLI Producer
### Start the CLI Producer

`bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic <TOPIC_NAME>`

example payload - no key

`{"orderId": "46cf44ff-7459-4720-a52-356cle9eb9ca", "item": "item-4"}`


### Producer message with key

`bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic <TOPIC_NAME> --property parse.key=true --property key.separator=:`

example payload - with key - note the key shown here is "123"

`"123": {"orderId": "00a0836c-7b41-4dce-ae9b-46ccd20f0de3", "item": "item-9"}`



## CLI Consumer
### Help

`bin/kafka-console-consumer.sh --help`

### Start the CLI Consumer

`bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic <TOPIC_NAME>`

### Consumer show message key

`bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic <TOPIC_NAME> --property print.key=true --property key.separator=:`



## Topics

### List 

`bin/kafka-topics.sh --bootstrap-server localhost:9092 --list`

### Create

`bin/kafka-topics.sh -bootstrap-server localhost:9092 --create --topic <TOPIC_NAME>`

### Describe (Get Info on topic)

`bin/kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic <TOPIC_NAME>`

### Modify a topic
note this example changes the number of partitions on the topic

`bin/kafka-topics.sh --bootstrap-server localhost:9092 --alter --topic <TOPIC_NAME> --partitions 3`

### Delete a topic

`bin/kafka-topics.sh --bootstrap-server localhost:9092 --delete --topic <TOPIC_NAME>`


## Consumer Groups

### List

`bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list`

### Describe (Get more info)

`bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group <GROUP_NAME>`

### State

`bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group <GROUP_NAME> --state`

### Members of group

`bin/kafka-consumer-groups.sh --bootstrap-server localhost: 9092 --describe --group <GROUP_NAME> --members`




