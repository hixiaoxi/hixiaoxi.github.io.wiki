This tutorial will give the steps for installing and testing GraphLab.

Before you install GraphLab on your Cluster, you need make sure that:

    1. You ssh from one node of your cluster to every node of your cluster without password. This is required by distributed GraphLab.


## Step 1: Downloading and Installing Spark
### Step 1.1: Downloading Spark
You can download spark-0.7.3 from this [link](http://spark-project.org/download/spark-0.7.3-sources.tgz): http://spark-project.org/download/spark-0.7.3-sources.tgz.

### Step 1.2: Installing Spark
Unpack the `spark-0.7.3-sources.tgz` in any directory you want. Use the this command for unpacking:`tar -xzvf spark-0.7.3-sources.tgz`.

You need to make sure that you are the owner of the directory you chose. Suppose that the user name of system is `user`, and the group of your user is `usergroup` you can use the following command to give yourself the ownership of the directory,  :`chown -R user:usergroup spark-0.7.3`.

Then you need to configure the Hadoop version in SparkBuild.scala. This file is in this path: `spark-0.7.3/project/SparkBuild.scala`.

You can set the Hadoop version in line 13, we use Hadoop 1.1.2, so our line 13 of SparkBuild.scala is: `val HADOOP_VERSION = "1.1.2"`.

Then at the top level folder of Spark, run this command to install Spark : `sbt/sbt package`.

**About Hadoop and Spark:**

Spark uses the Hadoop core library to talk to HDFS and other Hadoop-supported storage systems. Because the HDFS protocol has changed in different versions of Hadoop, you must build Spark against the same version that your cluster runs. You can change the version by setting the HADOOP_VERSION variable at the top of project/SparkBuild.scala, then rebuilding Spark (sbt/sbt clean compile).

Source codes of all examples are in this path: `spark-0.7.3/examples/src/main/scala/spark/examples`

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


Use git command to clone repository from GitHub: `git clone https://github.com/graphlab-code/graphlab`.

Algorithm:

./als smallnetflix/ --max_iter=5 --lambda=0.065 --ncpus=4 --prediction=predication/predication

Distributed Version:

/files2/scratch/xiling/openmpi-1.7.2-installed/bin/mpiexec -n 2 -hostfile ~/machines release/toolkits/collaborative_filtering/als  --matrix release/toolkits/collaborative_filtering/smallnetflix/ --max_iter=3 --ncpus=1 --minval=1 --maxval=5 --predictions=out_file

~/machines:
```
social10
social11
social12
social13
social14
social15
social16
social17
social18
social19
```