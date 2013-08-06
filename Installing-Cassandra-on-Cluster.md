Before you install Cassandra on your Cluster, you need make sure that:

    1. You have Java and the latest JDK on your Cluster system.

In this tutorial, we will build a cluster with ten nodes. There is no Master Node and Slave Node in Cassandra. 

**According to DataStax:**
Cassandra does not use a master/slave architecture, but instead uses a peer-to-peer implementation, which avoids the pitfalls, latency problems, single point of failure issues, and performance headaches associated with master/slave setups. 

We will create a Cassandra cluster with two data centers. Our ten nodes in Cluster are:
```
10.1.1.242 priv-social10
10.1.1.243 priv-social11
10.1.1.244 priv-social12
10.1.1.245 priv-social13
10.1.1.246 priv-social14
10.1.1.247 priv-social15
10.1.1.248 priv-social16
10.1.1.249 priv-social17
10.1.1.250 priv-social18
10.1.1.251 priv-social19
```
## Step 1: Downloading and Installing Cassandra

###Step 1.1: Downloading Cassandra
You can use this [link](http://mirror.symnds.com/software/Apache/cassandra/1.2.6/apache-cassandra-1.2.6-bin.tar.gz) (http://mirror.symnds.com/software/Apache/cassandra/1.2.6/apache-cassandra-1.2.6-bin.tar.gz) to download `cassandra-1.2.6`.
###Step 1.2: Installing Cassandra
Unpack the `apache-cassandra-1.2.6-bin.tar.gz` in any directory you want, I put it in `/files2/scratch`. Use the following command for unpacking: `tar -xzvf apache-cassandra-1.2.6-bin.tar.gz`.

You need to make sure that you are the owner of the directory you chose. Suppose that the user name of your cluster is `user`, the group of `user` is `usergroup`, you can use the following command to give yourself the ownership of the directory: `chown -R user:usergroup apache-cassandra-1.2.6`.
## Step 2: Configuring Cassandra
If you have `root` ownership, you need just configure `cassandra.yaml`. If you do NOT have `root` ownership, you may need configure some other files. In this tutorial, we will do the configuration without root ownership. There are three steps for configuring Cassandra.
###Step 2.1: Configuring data and log directory.
As we do NOT have root ownership, we need to make the directories for Cassandra's data and Cassandra's log. In this tutorial, we put data and log in `apache-cassandra-1.2.6` install folder.

In the folder `apache-cassandra-1.2.6`, create a new folder for Cassandra's data and Cassandra's log: `mkdir cassandra-data`.

Then in the folder `apache-cassandra-1.2.6/cassandra-data`, create three folders: `mkdir data saved_caches commitlog`.

Then we need to set these three folders in `cassandra.yaml` file. The path of this file is `/files2/scratch/apache-cassandra-1.2.6/conf/cassandra.yaml`.

You need to modify the `data_file_directories` at line 114 to this :
```
data_file_directories:
    - /files2/scratch/apache-cassandra-1.2.6/cassandra-data/data/
```

You need to modify the `commitlog_directory` at 117 to this:
```
commitlog_directory: /files2/scratch/xiling/apache-cassandra-1.2.6/cassandra-data/commitlog/
```

You need to modify the `saved_caches_directory` at 197 to this:
```
saved_caches_directory: /files2/scratch/xiling/apache-cassandra-1.2.6/cassandra-data/saved_caches/
```

###Step 2.2: Configuring log4j-server.properties

The path of this file is: `apache-cassandra-1.2.6/conf/log4j-server.properties`.

In `log4j-server.properties`, you should set `log4j.appender.R.File` (log file) for Cassandra. You should set like this:
```
log4j.appender.R.File=/files2/scratch/apache-cassandra-1.2.6/cassandra-data/system.log
```
###Step 2.3: Configuring for multiple data centers
In order to configure multiple data centers, we need to modify the `cassandra.yaml` The path of this file is: `/files2/scratch/apache-cassandra-1.2.6/conf/cassandra.yaml`. In this tutorial, we will set two data centers on ten nodes. Each data center will have one `seed node`.

**What is `seed node` in Cassandra?** (Quoted from FAQ of DataStax)
A seed node in Cassandra is a node that is contacted by other nodes when they first start up and join the cluster. A cluster can have multiple seed nodes. Cassandra uses a protocol called gossip to discover location and state information about the other nodes participating in a Cassandra cluster. When a node first starts, it contacts a seed node to bootstrap the gossip communication process. The seed node designation has no purpose other than bootstrapping new nodes joining the cluster. Seed nodes are not a single point of failure. 

So our structure is:
```
Data Center One:
10.1.1.242 priv-social10 Seed Node
10.1.1.243 priv-social11
10.1.1.244 priv-social12
10.1.1.245 priv-social13
10.1.1.246 priv-social14

Data Center Two:
10.1.1.247 priv-social15 Seed Node
10.1.1.248 priv-social16
10.1.1.249 priv-social17
10.1.1.250 priv-social18
10.1.1.251 priv-social19
```

In file `cassandra.yaml`, you need to indict the some parameters for Cassandra cluster. We will take social10 as example.
You need make following modifications:
```
cluster_name: 'Test Cluster'
num_tokens: 256
seed_provider:
  - class_name: org.apache.cassandra.locator.SimpleSeedProvider
    parameters:
         - seeds:  "10.1.1.242,10.1.1.247"
listen_address: 10.1.1.242
endpoint_snitch: PropertyFileSnitch
```

The modifications for `social 11` - `social 19` are the same as `social 10` except for the listen_address. For example, the listen_address of `social 11` is `10.1.1.243`.

###Step 2.4: Configuring cassandra-topology.properties

The path of this file is: `/files2/scratch/apache-cassandra-1.2.6/conf/cassandra-topology.properties`
 
You need to indict the data center, seed node in this file. You may have the following configuration file:

```
# Cassandra Node IP=Data Center:Rack
10.1.1.242=DC1:RAC1
10.1.1.243=DC1:RAC1
10.1.1.244=DC1:RAC1
10.1.1.245=DC1:RAC1
10.1.1.246=DC1:RAC1
10.1.1.247=DC2:RAC1
10.1.1.248=DC2:RAC1
10.1.1.249=DC2:RAC1
10.1.1.250=DC2:RAC1
10.1.1.251=DC2:RAC1

# default for unknown nodes
default=DC1:RAC1
```
###Step 2.5: OpenJDK Problem

If your system uses OpenJDK, you will have the following problem when you start Cassandra. This problem only happens for OpenJDK. 
```
xss =  -ea -javaagent:./../lib/jamm-0.2.5.jar -XX:+UseThreadPriorities -XX:ThreadPriorityPolicy=42 
-Xms4G -Xmx4G -Xmn800M -XX:    +HeapDumpOnOutOfMemoryError -Xss128k
```
You need change the stack size in line 185 of cassandra-env.sh. You need change the -Xss180k to a higher value. -Xss280K works for my Cassandra cluster.

The path of this file is: `apache-cassandra-1.2.6/conf/cassandra-env.sh`.
```
if [ "`uname`" = "Linux" ] ; then
  # reduce the per-thread stack size to minimize the impact of Thrift
  # thread-per-client.  (Best practice is for client connections to
  # be pooled anyway.) Only do so on Linux where it is known to be
  # supported.
  # u34 and greater need 180k
  JVM_OPTS="$JVM_OPTS -Xss280k"
fi
echo "xss = $JVM_OPTS"
```

You are ready to go.

## Step 3: Start, and Test
###Step 3.1: Start
At the directory `apache-cassandra-1.2.6/bin`, use this command to start cassandra: `./cassandra -f` in front ground. You can also use this command to start cassandra: `./cassandra` in back ground.

You need to start the seed node first, then start other node. You can use this command `bin/nodetool status` to check the status of cassandra cluster and get the following result:
```
Datacenter: DC1
===============
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address     Load       Tokens  Owns (effective)  Host ID                               Rack
UN  10.1.1.246  173.59 KB  256     9.8%              a56f5ebe-fa60-4629-b7dc-c8ab2b2b9da8  RAC1
UN  10.1.1.244  159.6 KB   256     11.0%             c0639266-0b3f-462c-aee5-17ba39ca4cbf  RAC1
UN  10.1.1.245  173.84 KB  256     10.3%             4aae02ab-61b3-49f3-82d9-2ddfbfe5c7f8  RAC1
UN  10.1.1.242  173.27 KB  256     9.5%              82abae9b-f2a0-4059-9852-51fe4441cdb3  RAC1
UN  10.1.1.243  169.3 KB   256     10.8%             0a979610-8f70-4ed8-8c53-d1034c3635a9  RAC1
Datacenter: DC2
===============
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address     Load       Tokens  Owns (effective)  Host ID                               Rack
UN  10.1.1.247  164.5 KB   256     9.7%              6e7eecf5-ac2a-40df-902c-634b18e0a9f9  RAC1
UN  10.1.1.250  149.71 KB  256     9.3%              d85b367b-50b2-45d3-9494-438ddd5bc1da  RAC1
UN  10.1.1.251  178.51 KB  256     8.8%              f069c2cb-0534-4395-9acf-abd11562f7ca  RAC1
UN  10.1.1.248  168.91 KB  256     10.4%             52732776-05ac-43fe-a1d6-dc11e0cbce23  RAC1
UN  10.1.1.249  178.38 KB  256     10.4%             2f884b06-baec-4143-9c46-ad70ef91c127  RAC1

```
###Step 3.2: Test
At node's directory 'apache-cassandra-1.2.6', use this command to login `Cassandra Shell`: `bin/cassandra-cli`. Then you will get into Cassandra Shell with following information:

```
Connected to: "Test Cluster" on 127.0.0.1/9160
Welcome to Cassandra CLI version 1.2.6

Type 'help;' or '?' for help.
Type 'quit;' or 'exit;' to quit.

[default@unknown] 
```

Enjoy Cassandra at Cluster.

