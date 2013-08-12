Apache Mahout which runs on Hadoop is a new Apache project to create scalable, machine learning algorithms. The Apache Mahout™ machine learning library's goal is to build scalable machine learning libraries.

Before you install Mahout on your Cluster, you need make sure that:

    1. You have Java and the latest JDK on your Cluster.

    2. You have ssh on your Cluster.

    3. You have Hadoop running on your Cluster.


In this tutorial, we will configure and test Mahout on a Hadoop cluster with one master node and nine slave nodes.
Master Node: 
```
129.105.126.242 priv-social10
```
Slave Nodes:
```
129.105.126.243 priv-social11
129.105.126.244 priv-social12
129.105.126.245 priv-social13
129.105.126.246 priv-social14
129.105.126.247 priv-social15
129.105.126.248 priv-social16
129.105.126.249 priv-social17
129.105.126.250 priv-social18
129.105.126.251 priv-social19
```
## Step 1: Download the Released Mahout
### Step 1.1: Download
You can use this [link](mirror.symnds.com/software/Apache/mahout/0.8/mahout-distribution-0.8.tar.gz) to download Mahout 0.8 (http://mirror.symnds.com/software/Apache/mahout/0.8/mahout-distribution-0.8.tar.gz)

### Step 1.2: Installing Mahout
Unpack the `mahout-distribution-0.8.tar.gz` in any directory you want, I put it in /tmp. Use the following command for unpacking:`tar -xzvf mahout-distribution-0.8.tar.gz`.

You need to make sure that you are the owner of the directory you chose. Suppose that the user name of system is `user`, you can use the following command to give yourself the ownership of the directory,  :`chown -R user:user mahout-distribution-0.8`.

### Step 1.3: Setting Environment Variables

We need set HADOOP_HOME and MAHOUT_HOME before testing.
```
export HADOOP_HOME=/tmp/hadoop-1.1.2
export PATH=$HADOOP_HOME/bin:$PATH

export MAHOUT_HOME=/tmp/mahout-distribution-0.8
export PATH=$MAHOUT_HOME/bin:$PATH
```

## Step 2: Testing Mahout
There is no need for configuring Mahout, so we are ready for testing now.

We will do 3 test examples in this tutorial.
### Step 2.1: Twenty Newsgroups Classification Example
The 20 Newsgroups data set is a collection of approximately 20,000 newsgroup documents, partitioned (nearly) evenly across 20 different newsgroups. The 20 newsgroups collection has become a popular data set for experiments in text applications of machine learning techniques, such as text classification and text clustering. We will use Mahout Bayes Classifier to create a model that would classify a new document into one of the 20 newsgroup.

You need download data file first and then run this script in `mahout-distribution-0.8` folder: ./examples/bin/classify-20newsgroups.sh 

**Note:**
This script only download data from website, but it doesn't put test data into HDFS. So you need put test data into HDFS manually.

You can download test data from this address: http://people.csail.mit.edu/jrennie/20Newsgroups/20news-bydate.tar.gz.

Then unzip this package, you will get 20news-bydate-test and 20news-bydate-train/. Copy these two folder to HDFS:

hadoop fs -put 20news-bydate-test 20news-bydate-train /tmp/mahout-work-download/20news-all

Then you are ready to run this script in `mahout-distribution-0.8` folder: ./examples/bin/classify-20newsgroups.sh.

And you will get the similar result:
```
=======================================================
Confusion Matrix
-------------------------------------------------------
a   b   c   d   e   f   g   h   i   j   k   l   m   n   o   p   q   r   s   t   u   <--Classified as
381 0   0   0   0   9   1   0   0   0   1   0   0   2   0   1   0   0   3   0   0    |  398  a     = rec.motorcycles
1   284 0   0   0   0   1   0   6   3   11  0   66  3   0   1   6   0   4   9   0    |  395  b     = comp.windows.x
2   0   339 2   0   3   5   1   0   0   0   0   1   1   12  1   7   0   2   0   0    |  376  c     = talk.politics.mideast
4   0   1   327 0   2   2   0   0   2   1   1   0   5   1   4   12  0   2   0   0    |  364  d     = talk.politics.guns
7   0   4   32  27  7   7   2   0   12  0   0   6   0   100 9   7   31  0   0   0    |  251  e     = talk.religion.misc
10  0   0   0   0   359 2   2   0   1   3   0   1   6   0   1   0   0   11  0   0    |  396  f     = rec.autos
0   0   0   0   0   1   383 9   1   0   0   0   0   0   0   0   0   0   3   0   0    |  397  g     = rec.sport.baseball
1   0   0   0   0   0   9   382 0   0   0   0   1   1   1   0   2   0   2   0   0    |  399  h     = rec.sport.hockey
2   0   0   0   0   4   3   0   330 4   4   0   5   12  0   0   2   0   12  7   0    |  385  i     = comp.sys.mac.hardware
0   3   0   0   0   0   1   0   0   368 0   0   10  4   1   3   2   0   2   0   0    |  394  j     = sci.space
0   0   0   0   0   3   1   0   27  2   291 0   11  25  0   0   1   0   13  18  0    |  392  k     = comp.sys.ibm.pc.hardware
8   0   1   109 0   6   11  4   1   18  0   98  1   3   11  10  27  1   1   0   0    |  310  l     = talk.politics.misc
0   11  0   0   0   3   6   0   10  6   11  0   299 13  0   2   13  0   7   8   0    |  389  m     = comp.graphics
6   0   1   0   0   4   2   0   5   2   12  0   8   321 0   4   14  0   8   6   0    |  393  n     = sci.electronics
2   0   0   0   0   0   4   1   0   3   1   0   3   1   372 6   0   2   1   2   0    |  398  o     = soc.religion.christian
4   0   0   1   0   2   3   3   0   4   2   0   7   12  6   342 1   0   9   0   0    |  396  p     = sci.med
0   1   0   1   0   1   4   0   3   0   1   0   8   4   0   2   369 0   1   1   0    |  396  q     = sci.crypt
10  0   4   10  1   5   6   2   2   6   2   0   2   1   86  15  14  152 0   1   0    |  319  r     = alt.atheism
4   0   0   0   0   9   1   1   8   1   12  0   3   6   0   2   0   0   341 2   0    |  390  s     = misc.forsale
8   5   0   0   0   1   6   0   8   5   50  0   40  2   1   0   9   0   3   256 0    |  394  t     = comp.os.ms-windows.misc
0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0    |  0    u     = unknown
```

### Step 2.2: Configuring core-site.xml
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
### Step 2.3: Configuring hdfs-site.xml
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
### Step 2.4: Configuring mapred-site.xml
The path of this file is: `hadoop-1.1.2/conf/mapred-site.xml`.

In `mapred-site.xml`, you should set three parameters: `mapred.job.tracker`, `mapred.tasktracker.map.tasks.maximum`, and `mapred.tasktracker.reduce.tasks.maximum`. 

`mapred.job.tracker` is the address for Hadoop Map/Reduce Administration. This address should be compsed by IP address of master node and port number of master node. The id address master node of my cluster is `129.105.126.130`, the common port number for `mapred.job.tracker` is `9001`. So my `mapred.job.tracker` is  `129.105.126.130:9001`.

`mapred.tasktracker.map.tasks.maximum` is the maximum number of Map function that can run simultaneously during one MapReduce job. If your computer has `two CPU`, then you can set this value to `2`. If your computer has `four CPU`, then you can set this value to `4` to take full advantage of your 'four CPU'. The maximum value of this parameter is the CPU number of your computer. `mapred.tasktracker.reduce.tasks.maximum` is the maximum number of Reduce function that can run simultaneously during one MapReduce job. `mapred.tasktracker.reduce.tasks.maximum` shares the same setting method with `mapred.tasktracker.map.tasks.maximum`.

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
</configuration>
```
### Step 2.5: Configuring masters
The path of this file is: `hadoop-1.1.2/conf/masters`.

In file `masters`, you need to indict the the master node. The default value is localhost, you may want to change it into the IP of your master node. For this tutorial, the IP of the master node is `129.105.126.130`. So we change the `localhost` to `129.105.126.130`. You need to make your `master` file similar to the following configuration:
```
129.105.126.130
```

### Step 2.6: Configuring slaves
The path of this file is: `hadoop-1.1.2/conf/slaves`.
In file `slaves`, you need to indict the slaves node. The default value is localhost, you may want to change it into the IP of your slaves node. For this tutorial, there are four slave nodes. You need to make your `slaves` file similar to the following configuration:
```
129.105.126.131
129.105.126.132
129.105.126.133
129.105.126.134
```
### Step 2.7: Sending hadoop-1.1.2 Folder to Slaves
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








According to https://coderwall.com/p/pkyhwq:

```

While running the Mahout Wikipedia examples, I found I had to call the example applications by full path:

$MAHOUT_HOME/bin/mahout org.apache.mahout.text.wikipedia.WikipediaXmlSplitter -d $MAHOUT_HOME/examples/temp/enwiki-latest-pages-articles.xml -o wikipedia/chunks -c 64

rather than just WikipediaXmlSplitter. Also be aware of case - the docs currently list wikipediaXMLSplitter.

```