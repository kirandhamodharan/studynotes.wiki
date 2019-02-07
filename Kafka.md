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