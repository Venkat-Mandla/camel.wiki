In Kafka the communication between the clients and the servers is done with a simple, high-performance, language agnostic TCP protocol.
For more details on Kafka..[here you go](http://kafka.apache.org/)


To install Kafka, prerequisites are:
Java must be installed
ZooKeeper must to be set up (ZooKeeper manages the Kafka cluster state)

## ZooKeeper Setup

1. Download [ZooKeeper](https://www.apache.org/dyn/closer.cgi/zookeeper/).
2. Unzip the file. 
3. Inside the conf directory, rename the file zoo_sample.cfg as **zoo**.cfg which contains information configuration for ZooKeeper, i.e. on which port the ZooKeeper instance will listen, data directory, etc. 
4. The default listen port is 2181. You can change this port by changing clientPort.
5. The default data directory is /tmp/data. Change this, as you will not want ZooKeeper's data to be deleted after some random timeframe. Create a folder with the name data in the ZooKeeper directory and change the dataDir in zoo.cfg.
6. Go to the bin directory.
7. Start ZooKeeper by executing the command ./zkServer.sh start.
8. Stop ZooKeeper by stopping the command ./zkServer.sh stop.


## Kafka Setup
1. Download Kafka binaries from [here](https://kafka.apache.org/downloads).
2. Unzip this file. The Kafka instance (Broker) configurations are kept in the config directory.
3. Go to the config directory. Open the file server.properties.
4. Remove the comment from listeners property, i.e. listeners=PLAINTEXT://:9092. The Kafka broker will listen on port 9092.
5. Change log.dirs to /kafka_home_directory/kafka-logs.
6. Check the zookeeper.connect property and change it as per your needs. The Kafka broker will connect to this ZooKeeper instance.
7. Go to the Kafka home directory and execute the command ./bin/kafka-server-start.sh config/server.properties.
8. Stop the Kafka broker through the command ./bin/kafka-server-stop.sh.

## Kafka Broker Properties
1. broker.id: The ID of the broker instance in a cluster. 
2. zookeeper.connect: The ZooKeeper address (can list multiple addresses comma-separated for the ZooKeeper cluster). Example: localhost:2181,localhost:2182
3.zookeeper.connection.timeout.ms: Time to wait before going down if, for some reason, the broker is not able to connect.

## Socket Server Properties
1. socket.send.buffer.bytes: The send buffer used by the socket server.
2. socket.receive.buffer.bytes: The socket server receives a buffer for network requests.
3. socket.request.max.bytes: The maximum request size the server will allow. This prevents the server from running out of memory.

## Flush Properties
1. Each arriving message at the Kafka broker is written into a segment file. The catch here is that this data is not written to the disk directly. It is buffered first. The below two properties define when data will be flushed to disk. Very large flush intervals may lead to latency spikes when the flush happens and a very small flush interval may lead to excessive seeks.
2. log.flush.interval.messages: Threshold for message count that is once reached all messages are flushed to the disk.
3. log.flush.interval.ms: Periodic time interval after which all messages will be flushed into the disk.

## Log Retention
1. As discussed above, messages are written into a segment file. The following policies define when these files will be removed.
2. log.retention.hours: The minimum age of the segment file to be eligible for deletion due to age.
3. log.retention.bytes: A size-based retention policy for logs. Segments are pruned from the log unless the remaining segments drop below log.retention.bytes.
4. log.segment.bytes: Size of the segment after which a new segment will be created.
5.log.retention.check.interval.ms: Periodic time interval after which log segments are checked for deletion as per the retention policy. If both retention policies are set, then segments are deleted when either criterion is met.
