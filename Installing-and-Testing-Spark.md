Spark is a `distributed`, `in memory`, `real time` data processing framework. To run programs faster, Spark provides primitives for `in-memory` cluster computing: your job can load data into memory and query it repeatedly much more quickly than with `disk-based` systems like Hadoop MapReduce. To make programming faster, Spark provides clean, concise APIs in `Scala`, `Java` and `Python`. You can also use Spark interactively from the Scala and Python shells to rapidly query big datasets.

Before you install Spark on your Cluster, you need make sure that:

    1. You have Hadoop installed on your Cluster system.

    2. You have Scala 2.9.3 installed on every node of your Cluster system.

    3. You have edit ~/.bash_profile for Hadoop and Scala on every node of your Cluster system.


**NOTE**: Only Scala 2.9.3 works with Spark 0.7.3.

## Step 1: Downloading and Installing Spark
### Step 1.1: Downloading Spark
You can download spark-0.7.3 from this [link](http://spark-project.org/download/spark-0.7.3-sources.tgz): http://spark-project.org/download/spark-0.7.3-sources.tgz.

### Step 1.2: Installing Spark
Unpack the `spark-0.7.3-sources.tgz` in any directory you want. Use the this command for unpacking:`tar -xzvf spark-0.7.3-sources.tgz`.

You need to make sure that you are the owner of the directory you chose. Suppose that the user name of system is `user`, you can use the following command to give yourself the ownership of the directory,  :`chown -R user:user spark-0.7.3`.

Then you need to configure the Hadoop version in SparkBuild.scala. This file is in this path: spark-0.7.3/project/SparkBuild.scala.

You can set the Hadoop version in line 13, we use Hadoop 1.1.2, so our line 13 is: `val HADOOP_VERSION = "1.1.2"`.

Then at the top level folder of Spark, you run this command to install: `sbt/sbt package`.

**About Hadoop and Spark:**

Spark uses the Hadoop core library to talk to HDFS and other Hadoop-supported storage systems. Because the HDFS protocol has changed in different versions of Hadoop, you must build Spark against the same version that your cluster runs. You can change the version by setting the HADOOP_VERSION variable at the top of project/SparkBuild.scala, then rebuilding Spark (sbt/sbt clean compile).

Source codes are in this path: `spark-0.7.3/examples/src/main/scala/spark/examples`

### Step 1.3: Setting Environment Variables

We need set HADOOP_HOME and MAHOUT_HOME before testing.
```
export HADOOP_HOME=/tmp/hadoop-1.1.2
export PATH=$HADOOP_HOME/bin:$PATH

export SCALA_HOME=/files2/scratch/xiling/scala-2.9.3
export PATH=$SCALA_HOME/bin:$PATH
 
export SPARK_HOME=/files2/scratch/xiling/spark-0.7.3
export PATH=$SPARK_HOME/bin:$PATH
```

## Step 2: Testing Spark
We are ready for testing now.

### Step 2.1: PI
We will run a PI program which computes the value of PI.

At the top level folder of Spark you can run this command to compute PI: `./run spark.examples.SparkPi`

You will get the following output:
```
...
3/08/26 16:44:16 INFO scheduler.DAGScheduler: Final stage: Stage 0 (map at SparkPi.scala:18)
13/08/26 16:44:16 INFO scheduler.DAGScheduler: Parents of final stage: List()
13/08/26 16:44:16 INFO scheduler.DAGScheduler: Missing parents: List()
13/08/26 16:44:16 INFO scheduler.DAGScheduler: Submitting Stage 0 (MappedRDD[1] at map at SparkPi.scala:18), which has no missing parents
13/08/26 16:44:16 INFO scheduler.DAGScheduler: Submitting 2 missing tasks from Stage 0 (MappedRDD[1] at map at SparkPi.scala:18)
13/08/26 16:44:16 INFO local.LocalScheduler: Running ResultTask(0, 0)
13/08/26 16:44:17 INFO local.LocalScheduler: Size of task 0 is 1344 bytes
13/08/26 16:44:17 INFO local.LocalScheduler: Fetching http://129.105.126.242:50575/jars/spark-examples_2.9.3-0.7.3.jar with timestamp 1377553456617
13/08/26 16:44:17 INFO spark.Utils: Fetching http://129.105.126.242:50575/jars/spark-examples_2.9.3-0.7.3.jar to /tmp/fetchFileTemp4506501177031218931.tmp
13/08/26 16:44:17 INFO local.LocalScheduler: Adding file:/tmp/spark-c771c84f-81fe-4742-95b8-2373e45f6088/spark-examples_2.9.3-0.7.3.jar to class loader
13/08/26 16:44:17 INFO local.LocalScheduler: Finished ResultTask(0, 0)
13/08/26 16:44:17 INFO local.LocalScheduler: Running ResultTask(0, 1)
13/08/26 16:44:17 INFO local.LocalScheduler: Size of task 1 is 1344 bytes
13/08/26 16:44:17 INFO scheduler.DAGScheduler: Completed ResultTask(0, 0)
13/08/26 16:44:17 INFO local.LocalScheduler: Finished ResultTask(0, 1)
13/08/26 16:44:17 INFO scheduler.DAGScheduler: Completed ResultTask(0, 1)
13/08/26 16:44:17 INFO scheduler.DAGScheduler: Stage 0 (map at SparkPi.scala:18) finished in 0.330 s
13/08/26 16:44:17 INFO spark.SparkContext: Job finished: reduce at SparkPi.scala:22, took 0.365590775 s
Pi is roughly 3.13688
```