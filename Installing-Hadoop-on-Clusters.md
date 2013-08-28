Before you install Hadoop in a big cluster, it is much helpful to ensure the compatibility versions for Hadoop and HBase. HBase need `sync` function to maintain all its data. And in order to use `sync` function, you need to use Hadoop with version `0.20.205.x` or higher version, including `Hadoop 1.0.0`. You must also turn on  `sync` function in order to maintain HBase's data: turn on `dfs.support.append` funtion in hafs-site.xml. In this tutorial, we will use `hadoop-1.1.2` and `hbase-0.94.8`. The following table is the compatibility table for Hadoop and HBase.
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
Before you install Hadoop on your Cluster, you need make sure that:

    1. You have Java and the latest JDK on your Cluster system.

    2. You have ssh on your Cluster system.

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
129.105.126.134 priv-social7
```



## Step 1: Edit hosts File and Enable SSH to localhost
### Step 1.1: Edit hosts File
First of all, you may need to modify the hosts file to indict IP of master node and slave nodes. This path of this file is: `/ect/hosts`.
You may need root authority to modify this file. You need to make your `hosts` file similar to the following file:
```
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
129.105.126.130 priv-social3
129.105.126.131 priv-social4
129.105.126.132 priv-social5
129.105.126.133 priv-social6
129.105.126.134 priv-social7
```

### Step 1.2: SSH localhost
We will use the following two commands to enable ssh localhost without password in `social3`:

`$:~ ssh-keygen -t rsa -P ""`

`$:~ cat $HOME/.ssh/id_rsa.pub >> $HOME/.ssh/authorized_keys`

(Use the default path $HOME/.ssh/id_rsa.pub, directly click **enter** after the first command)

Then you can cat the the id_rsa.pub into slaves' authorized_keys. Take `social4` as example, suppose that your user name is `user`, you can use the following two commands in `social3` to cat the id_rsa.pub of `social3` to `social4`: 
```
scp id_rsa.pub user@10.1.1.131:.
cat id_rsa.pub >> .ssh/authorized_keys
```
You need to login `social4`'s user directory between the first command and the second command.

## Step 2: Downloading and Installing Hadoop
### Step 2.1: Downloading Hadoop
You can use this [link](http://apache.osuosl.org/hadoop/common/stable/hadoop-1.1.2.tar.gz) (http://apache.osuosl.org/hadoop/common/stable/hadoop-1.1.2.tar.gz) to download `Hadoop-1.1.2`.

### Step 2.2: Installing Hadoop
Unpack the `hadoop-1.1.2.tar.gz` in any directory you want, I put it in /tmp. Use the following command for unpacking:`tar -xzvf hadoop-1.1.2.tar.gz`.

You need to make sure that you are the owner of the directory you chose. Suppose that the user name of system is `user`, you can use the following command to give yourself the ownership of the directory,  :`chown -R user:user hadoop-1.1.2`.

## Step 3: Configuring Hadoop
There are six files that you need edit in this step.
### Step 3.1: Configuring hadoop-env.sh
The path of this file is: `hadoop-1.1.2/conf/hadoop-env.sh`.

You need to modify the Java Home path first at line 9. Uncomment the export JAVA_HOME line (line 9) and set it to: `export JAVA_HOME=/usr/lib/jvm/java-1.6.0-openjdk-1.6.0.0.x86_64`. This is my JAVA_HOME path, you may need to modify this path according to your system.

Then you need modify the HADOOP_HEAPSIZE at line 15. Uncomment the export HADOOP_HEAPSIZE line (line 15) and set it to: `export HADOOP_HEAPSIZE=2000`.

### Step 3.2: Configuring core-site.xml
The path of this file is: `hadoop-1.1.2/conf/core-site.xml`.

In `core-site.xml`, you should set `hadoop.tmp.dir` (temp directory) for Hadoop. You can set whichever directory you like except under `/tmp` directory, the temp folder does not need exist, Hadoop will create it for you. But you need to make sure that you have the ownership of this folder. 

You can set `hadoop.tmp.dir` in `/tmp/hadoop` directory. Because Linux will only delete the files in `/tmp` directory if the files are not modified for 60 days.

You also need to set the `fs.default.name` in core-site.xml. This is the IP address and port number of master node. In our cluster, the IP address of master node is 129.105.126.130. And common port for Hadoop master node is 9000.
  
You need to make your `core-site.xml` similar to the following configuration:
```
<configuration>
    <property>
        <name>hadoop.tmp.dir</name>
        <value>/tmp/hdfs/hadoop</value>
        <description>A base for other temporary directories.</description>
    </property>
    <property>
        <name>fs.default.name</name>
        <value>hdfs://129.105.126.130:9000</value>
    </property>
    <property>
        <name>dfs.hosts.exclude</name>
        <value>excludes</value>
    </property>
</configuration>
```
### Step 3.3: Configuring hdfs-site.xml
The path of this file is: `hadoop-1.1.2/conf/hdfs-site.xml`.

In `hdfs-site.xml`, you should set `dfs.replication` (data replication number) for Hadoop. In this local Hadoop version, you can just set this value to `1`. In a real distribute system, you can set this value to some other number in order to guarantee the success of job flow and fulfill data backup. For instance, you set this value to 2, then Hadoop will put the same data in 2 different machine and use the nearest machine for the required data.

You need to make your `hdfs-site.xml` similar to the following configuration:
```
<configuration>
    <property>
        <name>dfs.replication</name>
        <value>1</value>
    </property>
</configuration>
```
### Step 3.4: Configuring mapred-site.xml
The path of this file is: `hadoop-1.1.2/conf/mapred-site.xml`.

In `mapred-site.xml`, you should set three parameters: `mapred.job.tracker`, `mapred.tasktracker.map.tasks.maximum`, and `mapred.tasktracker.reduce.tasks.maximum`. 

`mapred.job.tracker` is the address for Hadoop Map/Reduce Administration. This address should be compsed by IP address of master node and port number of master node. The id address master node of my cluster is `129.105.126.130`, the common port number for `mapred.job.tracker` is `9001`. So my `mapred.job.tracker` is  `129.105.126.130:9001`.

`mapred.tasktracker.map.tasks.maximum` is the maximum number of Map function that can run simultaneously during one MapReduce job. If your computer has `two CPU`, then you can set this value to `2`. If your computer has `four CPU`, then you can set this value to `4` to take full advantage of your 'four CPU'. The maximum value of this parameter is the CPU number of your computer. `mapred.tasktracker.reduce.tasks.maximum` is the maximum number of Reduce function that can run simultaneously during one MapReduce job. `mapred.tasktracker.reduce.tasks.maximum` shares the same setting method with `mapred.tasktracker.map.tasks.maximum`. 

If you run a big data example, you may need to modify the memory size for Map and Reduce. `mapred.map.child.java.opts` controls the memory size of Map. `mapred.reduce.child.java.opts` controls the memory size of Reduce. We use 2GB in this tutorial. 

You can refer this [link](http://hadoop.apache.org/docs/stable/cluster_setup.html) (http://hadoop.apache.org/docs/stable/cluster_setup.html) for `Real-World Cluster Configurations`.

You need to make your `mapred-site.xml` similar to the following configuration:
```
<configuration>
    <property>
        <name>mapred.job.tracker</name>
        <value>129.105.126.130:9001</value>
    </property>
    <property>
        <name>mapred.tasktracker.map.tasks.maximum</name>
        <value>2</value>
    </property>
    <property>
        <name>mapred.tasktracker.reduce.tasks.maximum</name>
        <value>2</value>
    </property>
    <property>
        <name>mapred.map.child.java.opts</name>
        <value>-Xmx2048m</value>
    </property>
    <property>
        <name>mapred.reduce.child.java.opts</name>
        <value>-Xmx2048m</value>
    </property>
</configuration>
```
### Step 3.5: Configuring masters
The path of this file is: `hadoop-1.1.2/conf/masters`.

In file `masters`, you need to indict the the master node. The default value is localhost, you may want to change it into the IP of your master node. For this tutorial, the IP of the master node is `129.105.126.130`. So we change the `localhost` to `129.105.126.130`. You need to make your `master` file similar to the following configuration:
```
129.105.126.130
```

### Step 3.6: Configuring slaves
The path of this file is: `hadoop-1.1.2/conf/slaves`.
In file `slaves`, you need to indict the slaves node. The default value is localhost, you may want to change it into the IP of your slaves node. For this tutorial, there are four slave nodes. You need to make your `slaves` file similar to the following configuration:
```
129.105.126.131
129.105.126.132
129.105.126.133
129.105.126.134
```
### Step 3.7: Sending hadoop-1.1.2 Folder to Slaves
After all the configurations, you need to send your `hadoop-1.1.2` folder to all `slaves` nodes. And the path of `hadoop-1.1.2` in `slaves` nodes must be the same with the path of `hadoop-1.1.2` in `master` node. 

## Step 4: Format, Start, and Test
This is the final step to install installing Hadoop on Cluster
### Step 4.1: Format
Hadoop need Hadoop Distributed File System (HDFS) to store data. So we need to format part of our disk into HDFS before running Hadoop. In your master node, change directory to `hadoop-1.1.2/bin`, then use this command to format: `./hadoop namenode -format`.

### Step 4.2: Start
Then at the same directory `hadoop-1.1.2/bin`, you need start the Hadoop by this command: `./start-all.sh `.  You can also check by access [NameNode](http://129.105.126.130:50070/dfshealth.jsp) `http://129.105.126.130:50070/dfshealth.jsp` and [Hadoop Map/Reduce Administration](http://129.105.126.130:50030/jobtracker.jsp) `http://129.105.126.130:50030/jobtracker.jsp`. (Modify the IP `129.105.126.130` to your master node's IP.) If your server has firewall, you can not direct access above two URL via your local machine's browser. You may use this command in master node or any slave node to check the information: `curl http://129.105.126.130:50070/dfshealth.jsp`.

If both `NameNode` and `Hadoop Map/Reduce Administration` can give you the running information of Hadoop, then everything works well. You can test by running sample program now.

### Step 4.3: Test
In the master node, at the directory `hadoop-1.1.2`, you can use this command to check every sample MapReduce program and their description: `bin/hadoop jar hadoop-examples-1.1.2.jar`.

You will get the output which is similar to the following output:
```
An example program must be given as the first argument.
Valid program names are:
  aggregatewordcount: An Aggregate based map/reduce program that counts the words in the input files.
  aggregatewordhist: An Aggregate based map/reduce program that computes the histogram of the words in the input files.
  dbcount: An example job that count the pageview counts from a database.
  grep: A map/reduce program that counts the matches of a regex in the input.
  join: A job that effects a join over sorted, equally partitioned datasets
  multifilewc: A job that counts words from several files.
  pentomino: A map/reduce tile laying program to find solutions to pentomino problems.
  pi: A map/reduce program that estimates Pi using monte-carlo method.
  randomtextwriter: A map/reduce program that writes 10GB of random textual data per node.
  randomwriter: A map/reduce program that writes 10GB of random data per node.
  secondarysort: An example defining a secondary sort to the reduce.
  sleep: A job that sleeps at each map and reduce task.
  sort: A map/reduce program that sorts the data written by the random writer.
  sudoku: A sudoku solver.
  teragen: Generate data for the terasort
  terasort: Run the terasort
  teravalidate: Checking results of terasort
  wordcount: A map/reduce program that counts the words in the input files.
```
The source code of these sample code are in this path: `hadoop-1.1.2/src/examples/org/apache/hadoop/examples`.

We can run the program `pi` that does not need input now. Use this command: `bin/hadoop jar hadoop-examples-1.1.2.jar pi 2 100`. After terminated, the `pi` program will give you the pi value.

Here are some basic test for distributed Hadoop and Hadoop in single node:
```
Sample	     DataSize	  Single Node 	  Four Nodes
WordCount	1G	  161 seconds	  122 seconds
                                          392 seconds
                                          570 seconds
```

Here are some Hadooop command:

`bin/hadoop dfs -mkdir myDir`: create myDir on dfs

`bin/hadoop dfs -put input myDir`: put input (folder or files) in myDir on dfs 


Enjoy Hadoop at you Cluster.







