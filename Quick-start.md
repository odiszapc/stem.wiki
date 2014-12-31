This document describes how to build and start single-node configuration of STEM cluster.

To build STEM from sources you'll need:

* Linux/Windows
* Oracle JVM HotSpot 7+
* Cassandra 2.0+
* Zookeeper
* Maven 2

First, install the latest JDK7 and Maven package manager.

#### Install Cassandra and Zookeeper:
1. Download Cassandra (http://archive.apache.org/dist/cassandra/2.0.9/apache-cassandra-2.0.9-bin.tar.gz) and extract it to `/opt/apache-cassandra-2.0.9`. No custom configuration here.

2. Start the Cassandra node: `/opt/apache-cassandra-2.0.9/bin/cassandra`

3. Download Zookeeer (http://apache-mirror.rbc.ru/pub/apache/zookeeper/zookeeper-3.4.6/zookeeper-3.4.6.tar.gz) and extract it into `/opt/zookeeper-3.4.6`

4. Create configuration file: `cp /opt/zookeeper-3.4.6/conf/zoo_sample.cfg /opt/zookeeper-3.4.6/conf/zoo.cfg`

5. Start Zookeeper instance: `/opt/zookeeper-3.4.6/bin/zkServer.sh start`

#### Install STEM
1. Prepare directories: `mkdir -p /opt/stem/clustermanager; mkdir /opt/stem/storagenode`

2. Download sources: `mkdir -p /opt/stem/src; cd /opt/stem/src; git clone https://github.com/odiszapc/stem.git`

3. Build: `cd /opt/stem/src/stem; mvn package -DskipTests`

4. Cluster manager and Storage node packages are located in `/opt/stem/src/release` directory as tar.gz archives, extract them into `/opt/stem/clustermanager` and `/opt/stem/storagenode` directories respectively

#### Start STEM
**Cluster Manager**:

1. Ensure Zookeeper and Cassandra have been started

2. Review `/opt/stem/clustermanager/conf/cluster.yaml` configuration file, it's self explained:

    zookeeper_endpoint: localhost:2181   # Where the Zookeeper lives
    web_listen_address: 0.0.0.0:9997     # REST API and Web UI

3. Start Cluster Manager: `/opt/stem/clustermanager/bin/cluster-manager.sh`

4. Initialize cluster talking REST to cluster manager instance: `curl http://localhost:9997/api/cluster/init -X POST -H "Content-Type: application/json" -d @/opt/stem/clustermanager/confinit_cluster.sample.json`

Feel free to see what's inside the json. Cluster will be initialized to use CRUSH as a partitioner with 100k of buckets, replication factor of 1 and local Cassandra meta store cluster.

If manager responds you with `{"message":"Cluster successfully created"}` you're on the right way. If not, welcome to our JIRA: http://tracker.stemstorage.org

**Storage Node**:

1. Open `/opt/stem/storagenode/conf/stem.yaml`. We interested in the two parameters:

    cluster_manager_endpoint: http://localhost:9997    # Cluster manager REST endpoint
    max_space_allocation_in_mb:                        # By default node uses entire disk for blob containers, for dev purposes we can set "1024" here to use ont 1GB for data

2. Start storage node: `/opt/stem/storagenode/bin/storage-node.sh`

3. To have a control of adding new nodes, each new one must be approved manually (this behaviour may be changed in future). Look what pending nodes we have by running `curl http://localhost:9997/api/cluster/unauthorized`. You'll see the list looks like:

    {
      "nodes": [
        {
          "id": "081955d7-8c46-47fe-bfb2-09e7413eb726", # <-- we need this ID
    ...

4. Now we need to approve the node by sending its id to cluster manager (DC1 and RACK1 are default values of datacenter and rack): `curl http://localhost:9997/api/cluster/authorize -X POST -H "Content-Type: application/json" -d "{\"nodeId
\":\"081955d7-8c46-47fe-bfb2-09e7413eb726\",\"datacenter\":\"DC1\",\"rack\":\"RACK1\"}"`

You'll see: `{"message":"Node was successfully added to cluster","result":"success"}`

Now cluster on a single node is running.
