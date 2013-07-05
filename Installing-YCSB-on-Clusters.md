Yahoo! Cloud Serving Benchmark (`YCSB`) project is a framework and common set of workloads for evaluating the performance of different `key-value` and `cloud` serving stores. The project comprises two things:

    The YCSB Client, an extensible workload generator
    The Core workloads, a set of workload scenarios to be executed by the generator

In this tutorial, we will install `YCSB` on clusters and run the benchmark for `HBase`. As the latest version of `YCSB` is published one year ago and the latest version of `Hadoop` and `HBase` are not compatible with the published `YCSB`, we need to download the source code of `YCSB` and install it according to the version of `Hadoop` and `HBase`. 

As the compatible problems among `Hadoop`, `HBase` and `YCSB`, we need to use `hadoop-1.1.2` and `hbase-0.94.7`. The following table is the compatibility table for Hadoop and HBase.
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
There are two methods to download YCSB, the first one is to use wget to get `ycsb-0.1.4` which is the latest release version of YCSB. But this latest release version of YCSB is released one year ago, there are many compatible problems among `Hadoop`, `HBase` and `ycsb-0.1.4`. If you use the released `ycsb-0.1.4`, you may get such a error when you test `HBase` via `YCSB`: `Not a host:port pair;`. So the first method does NOT work now.

You have to use the second method, `git` command, to clone the source code of YCSB to your cluster: 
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

## Step 3: Installing YCSB
In the folder `YCSB`, you need simply run this command to install `YCSB`: `mvn clean package`. You will get the some output which is similar with following output:
```
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building YCSB Release Distribution Builder 0.1.4
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- maven-clean-plugin:2.4.1:clean (default-clean) @ ycsb ---
[INFO] Deleting /tmp/xiling/YCSB/distribution/target
[INFO] 
[INFO] --- maven-checkstyle-plugin:2.6:checkstyle (validate) @ ycsb ---
[INFO] 
[INFO] --- maven-assembly-plugin:2.2.1:single (default) @ ycsb ---
[INFO] Reading assembly descriptor: src/main/assembly/distribution.xml
[INFO] Processing sources for module project: com.yahoo.ycsb:core:jar:0.1.4
[INFO] Processing sources for module project: com.yahoo.ycsb:cassandra-binding:jar:0.1.4
[INFO] Processing sources for module project: com.yahoo.ycsb:hbase-binding:jar:0.1.4
[INFO] Processing sources for module project: com.yahoo.ycsb:hypertable-binding:jar:0.1.4
[INFO] Processing sources for module project: com.yahoo.ycsb:dynamodb-binding:jar:0.1.4
[INFO] Processing sources for module project: com.yahoo.ycsb:infinispan-binding:jar:0.1.4
[INFO] Processing sources for module project: com.yahoo.ycsb:jdbc-binding:jar:0.1.4
[INFO] Processing sources for module project: com.yahoo.ycsb:mapkeeper-binding:jar:0.1.4
[INFO] Processing sources for module project: com.yahoo.ycsb:mongodb-binding:jar:0.1.4
[INFO] Processing sources for module project: com.yahoo.ycsb:orientdb-binding:jar:0.1.4
[INFO] Processing sources for module project: com.yahoo.ycsb:redis-binding:jar:0.1.4
[INFO] Processing sources for module project: com.yahoo.ycsb:voldemort-binding:jar:0.1.4
[INFO] Processing sources for module project: com.yahoo.ycsb:ycsb:pom:0.1.4
[INFO] Building tar : /tmp/xiling/YCSB/distribution/target/ycsb-0.1.4.tar.gz
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary:
[INFO] 
[INFO] YCSB Root ......................................... SUCCESS [1.660s]
[INFO] Core YCSB ......................................... SUCCESS [6.710s]
[INFO] Cassandra DB Binding .............................. SUCCESS [6.861s]
[INFO] HBase DB Binding .................................. SUCCESS [14.479s]
[INFO] Hypertable DB Binding ............................. SUCCESS [3.440s]
[INFO] DynamoDB DB Binding ............................... SUCCESS [4.128s]
[INFO] Infinispan DB Binding ............................. SUCCESS [14.112s]
[INFO] JDBC DB Binding ................................... SUCCESS [3.382s]
[INFO] Mapkeeper DB Binding .............................. SUCCESS [2.673s]
[INFO] Mongo DB Binding .................................. SUCCESS [2.201s]
[INFO] OrientDB Binding .................................. SUCCESS [2.529s]
[INFO] Redis DB Binding .................................. SUCCESS [2.212s]
[INFO] Voldemort DB Binding .............................. SUCCESS [2.455s]
[INFO] YCSB Release Distribution Builder ................. SUCCESS [11.115s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 1:18.142s
[INFO] Finished at: Fri Jul 05 15:44:36 CDT 2013
[INFO] Final Memory: 85M/396M
[INFO] ------------------------------------------------------------------------
```

## Step 4: Testing HBase via YCSB
###Step 4.1: Starting
Before you test `HBase` via `YCSB`, you need to make sure Hadoop has been already started. You can use this [link](http://129.105.126.130:50070/dfshealth.jsp) to check the status of Hadoop: `http://129.105.126.130:50070/dfshealth.jsp`. **You need to modify the IP according to your master node's IP.** 

You also need to make sure `HBase` has been already started. You can use this [link](http://129.105.126.130:60010/master-status) to check the status of HBase: `http://129.105.126.130:60010/master-status`. If your server has firewall, you can not direct access above two URL via your local machine's browser. You may use this command in master node or any slave node to check the information: `curl http://129.105.126.130:50070/dfshealth.jsp` for `Hadoop`, `curl http://129.105.126.130:60010/master-status` for `HBase`. **You need to modify the IP according to your master node's IP.**

If you get the information page about Hadoop and HBase, your Hadoop and HBase is working now.

###Step 4.2: Creating usertable
Before you running any HBase test via YCSB, you need create the default `usertable`.

At master node's or any slave node's directory 'hbase-0.94.8/bin', use this command to change into `HBase Shell`: `./hbase shell`. Then you will get into HBase Shell with following information:

```
HBase Shell; enter 'help<RETURN>' for list of supported commands.
Type "exit<RETURN>" to leave the HBase Shell
Version 0.94.8, r1485407, Wed May 22 20:53:13 UTC 2013

hbase(main):001:0>
```
Then you can use this command to create `usertable` of HBase: `create 'usertable', 'family'`.

```
HBase Shell; enter 'help<RETURN>' for list of supported commands.
Type "exit<RETURN>" to leave the HBase Shell
Version 0.94.8, r1485407, Wed May 22 20:53:13 UTC 2013

hbase(main):001:0> create 'usertable', 'family'
```
###Step 4.3: Testing HBase
In the folder `YCSB`, you can use this command to test HBase: `./bin/ycsb load hbase -P workloads/workloada -p columnfamily=family`.

In the above command, `columnfamily` is the column name of your `usertable`, `workloads/workloada` is the default workload configuration file. It gives the operation count and read/write ratio.

If you run the default `workloada`, you will get some output which is similar with the following output:
```
...
[OVERALL], RunTime(ms), 1169.0
[OVERALL], Throughput(ops/sec), 855.4319931565441
[UPDATE], Operations, 1
[UPDATE], AverageLatency(us), 340304.0
[UPDATE], MinLatency(us), 340304
[UPDATE], MaxLatency(us), 340304
[UPDATE], 95thPercentileLatency(ms), 340
[UPDATE], 99thPercentileLatency(ms), 340
...
```

There are six default workload configuration files in folder `YCSB/wordloads`. Please refer this [link](https://github.com/hixiaoxi/YCSB/wiki/Core-Workloads) (https://github.com/hixiaoxi/YCSB/wiki/Core-Workloads) about the details of these six default workload configuration files.

Enjoy YCSB at Cluster.

