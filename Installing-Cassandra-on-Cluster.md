Before you install Cassandra on your Cluster, you need make sure that:

    1. You have Java and the latest JDK on your Cluster system.

In this tutorial, we will build a cluster with ten nodes. There is no Master Node and Slave Node in Cassandra. 

**According to DataStax:**
Cassandra does not use a master/slave architecture, but instead uses a peer-to-peer implementation, which avoids the pitfalls, latency problems, single point of failure issues, and performance headaches associated with master/slave setups. 

Our ten nodes in Cluster are:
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

Then we need to set these three folders in `cassandra.yaml` file. `cassandra.yaml`'s path is `/files2/scratch/apache-cassandra-1.2.6/conf`.

 

The path of this file is: `hbase-0.94.8/conf/hbase-env.sh`

You need to modify the `JAVA_HOME` path first at line 29. Uncomment the export `JAVA_HOME` line (line 29) and set it to: `export JAVA_HOME=/Library/Java/Home`.

Then you need to modify the `HBASE_CLASSPATH` path first at line 32. Uncomment the export `HBASE_CLASSPATH` line (line 32) and set it to: `export HBASE_CLASSPATH=/usr/local/hadoop-1.1.2/conf`. Note: this path `/usr/local/hadoop-1.1.2/conf` indicts your conf folder of your Hadoop, you need to modify it according to your Hadoop path in your Cluster.

At last, you need modify the `HABASE_HEAPSIZE` at line 35. Uncomment the export HABASE_HEAPSIZE line (line 35) and set it to: `export HBASE_HEAPSIZE=1000`.

###Step 2.2: Configuring hbase-site.xml

The path of this file is: `hbase-0.94.8/conf/hbase-site.xml`.

In `hbase-site.xml`, you should set `hbase.rootdir` (root directory) for HBase. You should set this directory to some folder in your HDFS. You should also set `hbase.master` for HBase which you may need in your program to do `HBase` operations, such as input path or output path.

There are still two more configurations in `hbase-site.xml`: `hbase.zookeeper.quorum`, `hbase.zookeeper.property.dataDir`.

`hbase.zookeeper.quorum` indicts the slave node for hbase, and the number of slave should be odd number. `hbase.zookeeper.property.dataDir` is the data dictionary of zookeeper. 

You need to make your `hbase-site.xml` similar to the following configuration: 

```
<configuration>
    <property>
        <name>hbase.rootdir</name>
        <value>hdfs://129.105.126.130:9000/hbase</value>
    </property>
    <property>
        <name>hbase.cluster.distributed</name>
        <value>true</value>
    </property>
    <property>
        <name>hbase.master</name>
        <value>129.105.126.130:60000</value>
        <description>The host and port that the HBase master runs at.</description>
    </property>
    <property>
        <name>hbase.zookeeper.quorum</name>
        <value>129.105.126.131,129.105.126.132,129.105.126.133</value>
    </property>
    <property>
        <name>hbase.zookeeper.property.dataDir</name>
        <value>/tmp/xiling/hdfs/zookeeper</value>
        <description>Property from ZooKeeper's config zoo.cfg. The directory where the snapshot is stored.</description>
    </property>
</configuration>
```

You may need to make folder for HBase in HDFS. As in the above `hbase-site.xml`, `hbase.rootdir` is set to `hdfs://localhost:9000/hbase`, you need run this command under Hadoop folder to make the corresponding folder for HBase: `bin/hadoop dfs -mkdir hdfs://localhost:9000/hbase`. `hbase.cluster.distributed` means whether your system is distributed or not.

###Step 2.3: Configuring regionservers
The path of this file is: `hbase-0.94.8/conf/regionservers`.

In file `regionservers`, you need to indict the slaves node of HBase. The default value is localhost, you may want to change it into the IP of your slaves node of HBase. For this tutorial, there are `three` slave nodes. (Slave nodes must be `odd number`.) You need to make your `slaves` file similar to the following configuration:
```
129.105.126.131
129.105.126.132
129.105.126.133
```
###Step 2.4: Replacing Hadoop Core Jar File
As HBase use HDFS and HDFS comes from Hadoop, so you need to make sure the version of `hadoop-core-*.jar` in `hbase-0.94.8/lib` is the same with the version of `hadoop-core-*.jar` in `hadoop-1.1.2`. If they are not the same, you need to replace the `hadoop-core-*.jar` in `hbase-0.94.8/lib` with `hadoop-core-*.jar` in `hadoop-1.1.2`.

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

