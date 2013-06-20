Apache `HBase` is the `Hadoop` database, a distributed, scalable, big data store. This wiki page is the steps for installing `HBase` on `Mac OS X (10.8)`. There are compatibility problems between `Hadoop` and `HBase`. So you may need a compatible version for both `Hadoop` and `HBase`. We will use `hadoop-0.20.2` and `hbase-0.94.8` in this tutorial.

Before you install `HBase` on your Mac, you need make sure that:

    1. You have Java and the latest JDK on your OS X system.

    2. You have ssh on your OS X system.

    3. You have Hadoop running on your OS X system.

## Step 1: Downloading and Installing HBase
###Step 2.1: Downloading HBase
You can use this [link](http://apache.cs.utah.edu/hbase/stable/hbase-0.94.8.tar.gz) (http://apache.cs.utah.edu/hbase/stable/hbase-0.94.8.tar.gz) to download `hbase-0.94.8`.
###Step 2.2: Installing HBase
Unpack the `hbase-0.94.8.tar.gz` in any directory you want, I put it in `/usr/local/`. Use the following command for unpacking: `tar -xzvf hbase-0.94.8.tar.gz`.

You need to make sure that you are the owner of the directory you chose. Suppose that the user name of your Mac OS X is `user`, you can use the following command to give yourself the ownership of the directory: `chown -R user:user hadoop-0.20.2`.
## Step 2: Configuring HBase
