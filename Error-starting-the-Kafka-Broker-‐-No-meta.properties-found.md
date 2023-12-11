## Problem

When starting the Kafka broker it fails with the following message:

`ERROR Exiting Kafka due to fatal exception (kafka.Kafka$)
org.apache.kafka.common.KafkaException: No meta.properties found in /tmp/kraft-combined-logs (have you run `kafka-storage.sh` to format the directory?)`

By default the kafka log directory is created in /tmp e.g /tmp/kraft-combined-logs
which isn't the best place for it as the /tmp directory often gets cleaned out. 


## Solution

The log location has probably become corrupt or cleaned down and should be re-initialised using 

**`KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"`**

**`bin/kafka-storage.sh format -t $KAFKA_CLUSTER_ID -c config/kraft/server.properties`**

Then restart the kafka broker


A more permanent fix would be to change the location to somewhere other than /tmp 
This can be achieved by editing the config/kraft/server.properties file and changing the location specified by the **log.dirs** setting
Then re-initialise the log directory and restart the server by using the commands above