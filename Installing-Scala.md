Scala is necessary for Spark. If we want to install and test Spark. We need install Scala on every node of cluster first. Here is the tutorial for installing Scala.

Installing Scala is simple. Just download it and unzip it. You can download Scala from this link [link](www.scala-lang.org/files/archive/scala-2.10.2.tgz) www.scala-lang.org/files/archive/scala-2.10.2.tgz.

After downloading, you have a the file named scala-2.10.2.tgz. Unzip this file by using this command: `tar -xzvf scala-2.10.2.tgz`

Then you need to edit ~/.bash_profile to export the PATH for scala-2.10.2:
```
export SCALA_HOME=/PATH_TO_SCALA/scala-2.9.3
export PATH=$SCALA_HOME/bin:$PATH
```

At last, you scp scala-2.10.2 to every node of your cluster, and export the PATH on each node of your cluster.