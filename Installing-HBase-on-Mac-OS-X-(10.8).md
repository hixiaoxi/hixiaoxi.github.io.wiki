Apache `HBase` is the `Hadoop` database, a distributed, scalable, big data store. This wiki page is the steps for installing `HBase` on `Mac OS X (10.8)`. There are compatibility problems between `Hadoop` and `HBase`. So you may need a compatible version for both `Hadoop` and `HBase`. According to The Apache HBase™ Reference Guide, **"Selecting a Hadoop version is critical for your HBase deployment"**. We will use `hadoop-0.20.2` and `hbase-0.94.8` in this tutorial. These two versions are compatible on my Mac OS system.

Before you install `HBase` on your Mac, you need make sure that:

    1. You have Java and the latest JDK on your OS X system.

    2. You have ssh on your OS X system.

    3. You have Hadoop running on your OS X system.

## Step 1: Downloading and Installing HBase

###Step 1.1: Downloading HBase
You can use this [link](http://apache.cs.utah.edu/hbase/stable/hbase-0.94.8.tar.gz) (http://apache.cs.utah.edu/hbase/stable/hbase-0.94.8.tar.gz) to download `hbase-0.94.8`.
###Step 1.2: Installing HBase
Unpack the `hbase-0.94.8.tar.gz` in any directory you want, I put it in `/usr/local/`. Use the following command for unpacking: `tar -xzvf hbase-0.94.8.tar.gz`.

You need to make sure that you are the owner of the directory you chose. Suppose that the user name of your Mac OS X is `user`, you can use the following command to give yourself the ownership of the directory: `chown -R user:user hadoop-0.20.2`.
## Step 2: Configuring HBase
There are three steps for configuring HBase.
###Step 2.1: Configuring hbase-env.sh
The path of this file is: `hbase-0.94.8/conf/hbase-env.sh`

You need to modify the `JAVA_HOME` path first at line 29. Uncomment the export `JAVA_HOME` line (line 29) and set it to: `export JAVA_HOME=/Library/Java/Home`.

Then you need to modify the `HBASE_CLASSPATH` path first at line 32. Uncomment the export `HBASE_CLASSPATH` line (line 32) and set it to: `export HBASE_CLASSPATH=/usr/local/hadoop-0.20.2/conf`. Note: this path `/usr/local/hadoop-0.20.2/conf` indicts your conf folder of your Hadoop.

At last, you need modify the `HADOOP_HEAPSIZE` at line 35. Uncomment the export HADOOP_HEAPSIZE line (line 35) and set it to: `export HBASE_HEAPSIZE=1000`.

###Step 2.2: Configuring hbase-site.xml

The path of this file is: `hbase-0.94.8/conf/hbase-site.xml`.

In `hbase-site.xml`, you should set `hbase.rootdir` (root directory) for HBase. You should set this directory to some folder in your HDFS. You should also set `hbase.master` for HBase. Which you may need in your program to do `HBase` operations, such as input path or output path.

You need to make your `hbase-site.xml` similar to the following configuration: 

```
<configuration>
    <property>
        <name>hbase.rootdir</name>
        <value>hdfs://localhost:9000/hbase</value>
    </property>
    <property>
        <name>hbase.cluster.distributed</name>
        <value>true</value>
    </property>
    <property>
        <name>hbase.master</name>
        <value>localhost:60000</value>
        <description>The host and port that the HBase master runs at.</description>
    </property>
</configuration>
```

You may need to make folder for HBase in HDFS. As in `hbase-site.xml` my `hbase.rootdir` is `hdfs://localhost:9000/hbase`, I need run this command under Hadoop folder to make the corresponding folder for HBase: `bin/hadoop dfs -mkdir hdfs://localhost:9000/hbase`. `hbase.cluster.distributed` means whether your system is distributed or not. As you 

Then you can use your address of `hbase.master` to check the status of `HBase`.
