Spark is a `distributed`, `in memory`, `real time` data processing framework. To run programs faster, Spark provides primitives for `in-memory` cluster computing: your job can load data into memory and query it repeatedly much more quickly than with `disk-based` systems like Hadoop MapReduce. To make programming faster, Spark provides clean, concise APIs in `Scala`, `Java` and `Python`. You can also use Spark interactively from the Scala and Python shells to rapidly query big datasets.

Before you install Spark on your Cluster, you need make sure that:

    1. You have Hadoop installed on your Cluster system.

    2. You have Scala installed on every node of your Cluster system.

    3. You have edit ~/.bash_profile for Hadoop and Scala on every node of your Cluster system.




You can download spark-0.7.3 from this [link](http://spark-project.org/download/spark-0.7.3-sources.tgz): http://spark-project.org/download/spark-0.7.3-sources.tgz.


**About Hadoop and Spark:**

Spark uses the Hadoop core library to talk to HDFS and other Hadoop-supported storage systems. Because the HDFS protocol has changed in different versions of Hadoop, you must build Spark against the same version that your cluster runs. You can change the version by setting the HADOOP_VERSION variable at the top of project/SparkBuild.scala, then rebuilding Spark (sbt/sbt clean compile).

Source codes are in this path: `spark-0.7.3/examples/src/main/scala/spark/examples`