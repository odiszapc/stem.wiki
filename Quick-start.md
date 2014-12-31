This document describes how to build and start single-node configuration of STEM cluster.

**Requierements**

* Oracle JVM HotSpot 1.7
* Linux/Windows
* Cassandra 2.0+
* Zookeeper

Install Cassandra and Zookeeper:

1. Download Cassandra: http://archive.apache.org/dist/cassandra/2.0.9/apache-cassandra-2.0.9-bin.tar.gz and extract it to /opt/cassandra. No special configuration here.

2. Start Cassandra node: `/opt/cassandra/bin/cassandra start script`

3. Download Zookeeer: http://apache-mirror.rbc.ru/pub/apache/zookeeper/zookeeper-3.4.6/zookeeper-3.4.6.tar.gz and extract it into /opt/zookeeper

4. Create configuration file: `cp /opt/zookeeper/conf/zoo_sample.cfg /opt/zookeeper/conf/zoo.cfg`

5. Start Zookeeper instance: `/opt/zookeeper/bin/zkServer.sh start`

Install STEM components: Cluster manager and Storage Node

1. `mkdir /opt/stem; cd /opt/stem; git clone`
