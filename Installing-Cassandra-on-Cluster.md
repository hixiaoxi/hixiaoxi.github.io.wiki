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

## Step 3: Start, and Test
###Step 3.1: Start
Before you start HBase, you need to make sure Hadoop has been already started. You can use this [link](http://129.105.126.130:50070/dfshealth.jsp) to check the status of Hadoop: `http://129.105.126.130:50070/dfshealth.jsp`. **You need to modify the IP according to your master node's IP.**

At the directory `hbase-0.94.8/bin`, use this command to start HBase: `./start-hbase.sh`. If you meet the problem for starting `zookeeper`, `master`, or `regionserver`, use this command kill the process: `kill -9 process_number`. HBase's command `stop-all.sh` seems that can not close all process correctly sometimes. Then you can use this [link](http://129.105.126.130:60010/master-status) to check the status of HBase: `http://129.105.126.130:60010/master-status`. If your server has firewall, you can not direct access above two URL via your local machine's browser. You may use this command in master node or any slave node to check the information: `curl http://129.105.126.130:50070/dfshealth.jsp` for `Hadoop`, `curl http://129.105.126.130:60010/master-status` for `HBase`. **You need to modify the IP according to your master node's IP.**

If you get the information page about Hadoop and HBase, your Hadoop and HBase is working now.

###Step 3.2: Test
At master node's or any slave node's directory 'hbase-0.94.8/bin', use this command to change into `HBase Shell`: `./hbase shell`. Then you will get into HBase Shell with following information:

```
HBase Shell; enter 'help<RETURN>' for list of supported commands.
Type "exit<RETURN>" to leave the HBase Shell
Version 0.94.8, r1485407, Wed May 22 20:53:13 UTC 2013

hbase(main):001:0>
```
You can use this command to check the status of HBase: `status`.

```
HBase Shell; enter 'help<RETURN>' for list of supported commands.
Type "exit<RETURN>" to leave the HBase Shell
Version 0.94.8, r1485407, Wed May 22 20:53:13 UTC 2013

hbase(main):001:0> status
2 servers, 0 dead, 2.0000 average load
```

You can use this command to create tables in HBase: `create 't1', 'f1'`. `t1` is the name of table, 'f1' is the name of column.

```
hbase(main):001:0> create 't1', 'f1'
0 row(s) in 7.0830 seconds
```

You can use this command to insert data to table in HBase: `put 't1', 'r1', 'f1', 'bar'`. `t1` is the name of table, 'r1' is the name of row, 'f1' is the name of column. Table name and column name must be the same with what you created before. In this example, I use this command 'create 't1', 'f1'`. So I should use 't1' and 'f1' in the insert command.

```
hbase(main):002:0> put 't1', 'r1', 'f1', 'bar'
0 row(s) in 1.1590 seconds
```

You can use this command to show all tables in HBase: `list`. 

```
hbase(main):013:0> list
TABLE                                                                                                         
t1                                                                                                         
t2                                                                                                            
2 row(s) in 0.0460 seconds
```

You can use this command to show all rows in a particular table: `scan 't1'`.

```
hbase(main):004:0> scan 't1'
ROW                            COLUMN+CELL                                                                          
 r1                            column=f1:, timestamp=1371667797701, value=bar                                       
 r2                            column=f1:, timestamp=1371669866989, value=foo                                       
 r3                            column=f1:, timestamp=1371669881657, value=hello                                     
 r4                            column=f1:, timestamp=1371673293218, value=value4                                    
 ug                            column=f1:, timestamp=1371673303869, value=value4                                    
5 row(s) in 0.2540 seconds
```
Enjoy HBase at Cluster.

