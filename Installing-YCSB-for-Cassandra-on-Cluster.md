Yahoo! Cloud Serving Benchmark (`YCSB`) project is a framework and common set of workloads for evaluating the performance of different `key-value` and `cloud` serving stores. The project comprises two things:

    The YCSB Client, an extensible workload generator
    The Core workloads, a set of workload scenarios to be executed by the generator

In this tutorial, we will install `YCSB` on clusters and run the benchmark for `Cassandra`. As the latest version of `YCSB` is published one year ago and the latest version of `Cassandra` is not compatible with the published `YCSB`, we need to download the source code of `YCSB` and install it according to the version of `Cassandra`. 

Before you install YCSB on your Cluster, you need make sure that:

    1. You have Java and the latest JDK on your Cluster system.

    2. You have ssh on your Cluster system.

    3. You have Cassandra running on your Cluster system.


In this tutorial, we have already built a `Cassandra` cluster with ten nodes.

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
## Step 1: Downloading YCSB

###Step 1.1: Downloading YCSB
There are two methods to download YCSB, the first one is to use wget to get `ycsb-0.1.4` which is the latest release version of YCSB. But this latest release version of YCSB is released one year ago, there are many compatible problems between `Cassandra` and `ycsb-0.1.4`. So the first method does NOT work now.

You have to use the second method, `git` command, to clone the source code of YCSB to your cluster: 
```
git clone git://github.com/brianfrankcooper/YCSB.git
```
Then you will get all source code of YCSB in a folder named `YCSB`.

## Step 2: Configurating YCSB
Before you run command `mvn clean package` to install YCSB at the your folder `YCSB`, you need to modify the configuration file `pom.xml` to guarantee the correctness.

The path of this `pom.xml` is `YCSB/pom.xml`.

###Step 2.1: add dependency for slf4j-log4j12 and log4j

You need to add dependency for slf4j-log4j12 to avoid issue with SLF4J loading. This issue will have the following error:
```
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
```
As you need add dependency slf4j-log4j12 and slf4j-log4j12 needs log4j, you may also need to add dependency for log4j. 

So you need add dependency for slf4j-log4j12 and log4j after line 41, your line 33 - line 51 in pom.xml will be the following:

```
    <!--
    Nail down slf4j version to 1.6 so that it defaults to no-op logger.
    http://www.slf4j.org/codes.html#StaticLoggerBinder
    -->
    <dependency>
      <groupId>org.slf4j</groupId>
      <artifactId>slf4j-api</artifactId>
      <version>1.6.4</version>
    </dependency>
    <dependency>
      <groupId>org.slf4j</groupId>
      <artifactId>slf4j-log4j12</artifactId>
      <version>1.6.4</version>
    </dependency>
    <dependency>
      <groupId>log4j</groupId>
      <artifactId>log4j</artifactId>
      <version>1.2.17</version>
    </dependency>

```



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

## Step 4: Testing Cassandra via YCSB
###Step 4.1: Starting
Before you test `Cassandra`, you need to make sure `Cassandra` on all cluster nodes have been already started. You can use this command `jps` to check whether `Cassandra` has been started or not. If you get the following output, then you are ready.
```
32754 CassandraDaemon
```

###Step 4.2: Creating usertable
Before you running any `Cassandra` test via YCSB, you need create the default keyspace named `usertable` and the default column `data` .

At master node's directory 'apache-cassandra-1.2.6/bin', use this command to change into `Cassandra Shell`: `./cassandra-cli`. Then you will get into `Cassandra` Shell with following information:

```
Connected to: "Single Node Cluster" on 127.0.0.1/9160
Welcome to Cassandra CLI version 1.2.6

Type 'help;' or '?' for help.
Type 'quit;' or 'exit;' to quit.

[default@unknown] 
```
Then you can use this command to create `usertable` of Cassandra: `create keyspace usertable with placement_strategy = 'org.apache.cassandra.locator.SimpleStrategy' and strategy_options = [{replication_factor:1}];`

Then change your KeySpace to usertable: `use usertable;`

At last create the column for `usertable`: `create column family data with column_type = 'Standard' and comparator = 'UTF8Type';`
###Step 4.3: Testing Cassandra
In the folder `YCSB`, you can use this command to test Cassandra: 
```
./bin/ycsb load cassandra-10 -P workloads/workloada -p hosts=10.1.1.242,10.1.1.243,10.1.1.244,10.1.1.245,10.1.1.246,10.1.1.247,10.1.1.248,10.1.1.249,10.1.1.250,10.1.1.251 -p cassandra.connectionretries=1 -p cassandra.operationretries=1
```

In the above command, `hosts` is all the IPs of our ten nodes Cassandra Cluster, `workloads/workloada` is the default workload configuration file. It gives the operation count and read/write ratio.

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

