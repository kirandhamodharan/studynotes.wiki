# Kafka
Mulitple Producers (Applications that publish) --> Message Broker(s) --> Multiple consumers  
Publish - Subscribe model (Pub-sub model)  
Is open-source  
Distributes Architecture  
## Kafka Architecture
Producers - Produce / publish  
Kafka Brokers - set of servers  
Consumers - reading the data  
Zookeeper - coordination service - metadata  
Topics: category of messages  
Sales - create a topic SALES  
Topics -> partitions (should be <= no. of brokers)   

## Kafka Installation
* Download zookeeper
* Extract ``tar -xvf zookeeper.tar``
* Add ZOOKEEPER_HOME ENV variable  
``export ZOOKEEPER_HOME=/home/admin/Installations/Zookeeper/zookeeper-<>``    
``export PATH=${PATH}:${ZOOKEEPER_HOME}/bin``
* Start zooker service ``zkServer.sh start``
* Now install Kafka
* Download and extract ``tar -xvf kafka.tar``
* Configure server.properties (in config folder)
``listeners=MyListener://localhost:9092``  
``log.dirs=/Users/DHA0595/kiran/kafka_2.12-2.1.0/kafka-logs``
``zookeeper.connect=localhost:2181``  
* Start zookeeper service
``bin/zookeeper-server-start.sh config/zookeeper.properties``  
* Start kafka broker service
``bin/kafka-server-start.sh config/server.properties``  
* Testing: Start Producer
``bin/kafka-console-producer.sh --broker-list localhost:9092 --topic NewTopic``  
``bin/kafka-console-consumer.sh --bootstrap-server=localhost:9092 --topic NewTopic --from-beginning``
