This document describes how to build and start single-node configuration of STEM cluster.

To build STEM from sources you'll need:

* Linux/Windows
* Oracle JVM HotSpot 1.7
* Cassandra 2.0+
* Zookeeper
* Maven 2

First, install the latest JDK7 and Maven package manager.

#### Install Cassandra and Zookeeper:
1. Download Cassandra: http://archive.apache.org/dist/cassandra/2.0.9/apache-cassandra-2.0.9-bin.tar.gz and extract it to /opt/cassandra. No special configuration here.

2. Start Cassandra node: `/opt/cassandra/bin/cassandra start script`

3. Download Zookeeer: http://apache-mirror.rbc.ru/pub/apache/zookeeper/zookeeper-3.4.6/zookeeper-3.4.6.tar.gz and extract it into /opt/zookeeper

4. Create configuration file: `cp /opt/zookeeper/conf/zoo_sample.cfg /opt/zookeeper/conf/zoo.cfg`

5. Start Zookeeper instance: `/opt/zookeeper/bin/zkServer.sh start`

#### Install STEM components: Cluster manager and Storage Node
1. `mkdir -p /opt/stem/storagenode; mkdir /opt/stem/clustermanager`

2. `mkdir -p /opt/stem/src; cd /opt/stem/src; git clone git@github.com:odiszapc/stem.git`

3. `mvn package -DskipTests`

4. Cluster manager and Storage node packages are located in `/opt/stem/src/release` directory

5. Extract them to `/op/stem/clustermanager` and `opt/stem/storagenode` respectively

#### Start STEM
1. Ensure Zookeeper and Cassandra have been started

2. Review `/opt/stem/clustermanager/conf/cluster.yaml` configuration file, it's self explained:

    zookeeper_endpoint: localhost:2181
    web_listen_address: 0.0.0.0:9997

2. Start Cluster Manager: `/opt/stem/clustermanager/bin/cluster-manager.sh`

3. Initialize cluster with the following parameters: CRUSH algorithm with 100k of buckets, replication factor of 2 and localhost Cassandra meta store:

    curl http://localhost:9997/api/cluster/init -X POST -H "Content-Type: application/json" -d @/opt/stem/clustermanager/confinit_cluster.sample.json

If you see `{"message":"Cluster successfully created"}` you're on the right way. If not, welcome to our JIRA: http://tracker.stemstorage.org

4. Start storage node: `/opt/stem/storagenode/bin/storage-node.sh`