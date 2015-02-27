# Terminal No. 1
Turn on Zookeeper.

`/Users/ryanzotti/Documents/RZ_programs/storm4/zookeeper-3.3.4/bin/zkServer.sh start`

Turn on Kafka.

`/Users/ryanzotti/Documents/RZ_programs/storm4/kafka_2.8.0-0.8.0/bin/kafka-server-start.sh /Users/ryanzotti/Documents/RZ_programs/storm4/kafka_2.8.0-0.8.0/config/server.properties`

# Terminal No. 2
Turn on a Kafka producer. This is where you will enter your data.

`/Users/ryanzotti/Documents/RZ_programs/storm4/kafka_2.8.0-0.8.0/bin/kafka-console-producer.sh --topic=storm-sentence --broker-list=localhost:9092`

# Terminal No. 3
Turn on the code, which is a Kafka consumer.Go to the code directory.

`cd /Users/ryanzotti/Documents/RZ_programs/storm3/storm-kafka-0.8-plus-test`

Run the code.

`java -cp target/storm-kafka-0.8-plus-test-0.2.0-SNAPSHOT-jar-with-dependencies.jar storm.kafka.KafkaSpoutTestTopology localhost:2181`