
General Kafka CLI Commands
A quick reference for those commands covered in the course and a few more...

### Kafka Server
Start

`bin/kafka-server-start.sh config/kraft/server.properties`


Stop (Clean shutdown)

`bin/kafka-server-stop.sh`


### CLI Consumer
Help

`bin/kafka-console-consumer.sh --help`

Start the CLI Consumer

`bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic <TOPIC_NAME>`


### CLI Producer
Start the CLI Producer

`bin/kafka-console-producer.sh --bootstrap-server localhost:9092 _-topic <TOPIC_NAME>`


## Topics

List 

`bin/kafka-topics.sh --bootstrap-server localhost:9092 --list`

Create

`bin/kafka-topics.sh -bootstrap-server localhost:9092 --create --topic <TOPIC_NAME>`

Get Info on topic (describe)

`bin/kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic <TOPIC_NAME>`

Modify a topic
- number of partitions

`bin/kafka-topics.sh --bootstrap-server localhost:9092 --alter --topic <TOPIC_NAME> --partitions 3`


