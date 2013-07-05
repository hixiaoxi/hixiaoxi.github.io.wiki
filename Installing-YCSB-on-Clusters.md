Yahoo! Cloud Serving Benchmark (`YCSB`) project is a framework and common set of workloads for evaluating the performance of different “key-value” and “cloud” serving stores. The project comprises two things:

    The YCSB Client, an extensible workload generator
    The Core workloads, a set of workload scenarios to be executed by the generator

In this tutorial, we will install `YCSB` on clusters and run the benchmark for `HBase`. As the latest version of `YCSB` is published one year ago and the latest version of `Hadoop` and `HBase` are not compatible with the published `YCSB`, we need to download the source code of `YCSB` and install it according to our `Hadoop` and `HBase`.


Before you install HBase in a big cluster, it is much helpful to ensure the compatibility versions for Hadoop and HBase. According to The Apache HBase™ Reference Guide, **"Selecting a Hadoop version is critical for your HBase deployment"**. HBase need `sync` function to maintain all its data. And in order to use `sync` function, you need to use Hadoop with version `0.20.205.x` or higher version, including `Hadoop 1.0.0`. You must also turn on  `sync` function in order to maintain HBase's data: turn on `dfs.support.append` funtion in hafs-site.xml. In this tutorial, we will use `hadoop-1.1.2` and `hbase-0.94.8`. The following table is the compatibility table for Hadoop and HBase.
```
 	               HBase-0.92.x	HBase-0.94.x	HBase-0.95
Hadoop-0.20.205	            S               X               X
Hadoop-0.22.x 	            S               X               X
Hadoop-1.0.0-1.0.2[a] 	    S	            S	            X
Hadoop-1.0.3+	            S               S               S
Hadoop-1.1.x 	            NT	            S	            S
Hadoop-0.23.x 	            X	            S	            NT
Hadoop-2.x 	            X	            S	            S

[a] HBase requires hadoop 1.0.3 at a minimum;
there is an issue where we cannot find KerberosUtil compiling against earlier versions of Hadoop.
```
Before you install HBase on your Cluster, you need make sure that:

    1. You have Java and the latest JDK on your Cluster system.

    2. You have ssh on your Cluster system.

    3. You have Hadoop running on your Cluster system.

In this tutorial, we will build a cluster with one master node and four slave nodes.
Master Node: 
```
129.105.126.130 priv-social3
```
Slave Nodes: 
```
129.105.126.131 priv-social4
129.105.126.132 priv-social5
129.105.126.133 priv-social6
```

**The slave nodes should be odd number, please refer the reason in the following part, which is quoted from [The Apache HBase™ Reference Guide ](http://hbase.apache.org/book.html):**

**How many ZooKeepers should I run?**

You can run a ZooKeeper ensemble that comprises 1 node only but in production it is recommended that you run a ZooKeeper ensemble of 3, 5 or 7 machines; the more members an ensemble has, the more tolerant the ensemble is of host failures. Also, run an odd number of machines. In ZooKeeper, an even number of peers is supported, but it is normally not used because an even sized ensemble requires, proportionally, more peers to form a quorum than an odd sized ensemble requires. For example, an ensemble with 4 peers requires 3 to form a quorum, while an ensemble with 5 also requires 3 to form a quorum. Thus, an ensemble of 5 allows 2 peers to fail, and thus is more fault tolerant than the ensemble of 4, which allows only 1 down peer.

## Step 1: Downloading and Installing HBase

###Step 1.1: Downloading HBase
You can use this [link](http://apache.cs.utah.edu/hbase/stable/hbase-0.94.8.tar.gz) (http://apache.cs.utah.edu/hbase/stable/hbase-0.94.8.tar.gz) to download `hbase-0.94.8`.
###Step 1.2: Installing HBase
Unpack the `hbase-0.94.8.tar.gz` in any directory you want, I put it in `/tmp`. Use the following command for unpacking: `tar -xzvf hbase-0.94.8.tar.gz`.

You need to make sure that you are the owner of the directory you chose. Suppose that the user name of your cluster is `user`, you can use the following command to give yourself the ownership of the directory: `chown -R user:user hbase-094.8`.
## Step 2: Configuring HBase
There are three steps for configuring HBase.
###Step 2.1: Configuring hbase-env.sh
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

