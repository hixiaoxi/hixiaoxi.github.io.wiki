Yahoo! Cloud Serving Benchmark (`YCSB`) project is a framework and common set of workloads for evaluating the performance of different `key-value` and `cloud` serving stores. The project comprises two things:

    The YCSB Client, an extensible workload generator
    The Core workloads, a set of workload scenarios to be executed by the generator

In this tutorial, we will install `YCSB` on clusters and run the benchmark for `HBase`. As the latest version of `YCSB` is published one year ago and the latest version of `Hadoop` and `HBase` are not compatible with the published `YCSB`, we need to download the source code of `YCSB` and install it according to the version of `Hadoop` and `HBase`.

As the compatible problem among `Hadoop`, `HBase` and `YCSB`, we need to use `hadoop-1.1.2` and `hbase-0.94.7`. The following table is the compatibility table for Hadoop and HBase.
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
Before you install YCSB on your Cluster, you need make sure that:

    1. You have Java and the latest JDK on your Cluster system.

    2. You have ssh on your Cluster system.

    3. You have Hadoop running on your Cluster system.

    4. You have HBase running on your Cluster system.


In this tutorial, we have already built a cluster with one master node and three slave nodes.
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

## Step 1: Downloading YCSB

###Step 1.1: Downloading YCSB
You need use `git` command to clone the source code of YCSB to your cluster: 
```
git clone git://github.com/brianfrankcooper/YCSB.git
```
Then you will get all source code of YCSB in a folder named `YCSB`.

## Step 2: Configurating YCSB
Before you run command `mvn clean package` to install YCSB at the your folder `YCSB`, you need to modify the configuration file `pom.xml` to guarantee the correctness.

The path of this `pom.xml` is `YCSB/pom.xml`.

###Step 2.1: HBase version
First, you need to modify this file to indict which version HBase you use. As we use `hbase-0.94.7`, we need to change line 47 to `<hbase.version>0.94.7</hbase.version>`.

###Step 2.2: slf4j version

You need to modify the slf4j version to avoid issue with SLF4J binding. This issue will have the following error:
```
SLF4J: slf4j-api 1.6.x (or later) is incompatible with this binding.
SLF4J: Your binding is version 1.5.5 or earlier.
SLF4J: Upgrade your binding to version 1.6.x. or 2.0.x 
...
```
So you need to change slf4j version to 1.5.5 and you need change line 40 to `<version>1.5.5</version>`.

###Step 2.3: Elasticsearch
However, `slf4j 1.5.5` does NOT support `elasticsearch`. So you need to remove this project `elasticsearch` from `YCSB`. In order to remove `elasticsearch`, you just need to delete line 68 `<module>elasticsearch</module>`. That's all.

###Step 2.4: Replacing hbase-site.xml
You need to replace the default `hbase-site.xml` in `YCSB` with your `hbase-site.xml` in your `hbase-0.94.7`.

The path for `hbase-site.xml` in `YCSB` is : `YCSB/hbase/src/main/conf/hbase-site.xml`.
The path for `hbase-site.xml` in `hbase-0.94.7` is : `hbase-0.94.7/conf/hbase-site.xml`.

After replacing `hbase-site.xml`, you are ready to install YCSB.

## Step 3: Configurating YCSB
## Step 4: Start, and Test
###Step 4.1: Start
Before you start HBase, you need to make sure Hadoop has been already started. You can use this [link](http://129.105.126.130:50070/dfshealth.jsp) to check the status of Hadoop: `http://129.105.126.130:50070/dfshealth.jsp`. **You need to modify the IP according to your master node's IP.**

At the directory `hbase-0.94.8/bin`, use this command to start HBase: `./start-hbase.sh`. If you meet the problem for starting `zookeeper`, `master`, or `regionserver`, use this command kill the process: `kill -9 process_number`. HBase's command `stop-all.sh` seems that can not close all process correctly sometimes. Then you can use this [link](http://129.105.126.130:60010/master-status) to check the status of HBase: `http://129.105.126.130:60010/master-status`. If your server has firewall, you can not direct access above two URL via your local machine's browser. You may use this command in master node or any slave node to check the information: `curl http://129.105.126.130:50070/dfshealth.jsp` for `Hadoop`, `curl http://129.105.126.130:60010/master-status` for `HBase`. **You need to modify the IP according to your master node's IP.**

If you get the information page about Hadoop and HBase, your Hadoop and HBase is working now.

###Step 4.2: Test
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

