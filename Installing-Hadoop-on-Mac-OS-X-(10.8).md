Before you run Hadoop program on a big cluster of computers, it is helpful to debug and test the Hadoop program locally. Here are the steps for Installing Hadoop on Mac OS X (10.8). Because there are so many compatibility problems between Hadoop and Eclipse by using Homwbrew to install Hadoop automatically, we will download and install hadoop manually instead of using Homebrew. We will use hadoop-0.20.2 and eclipse-SDK-3.7.2-macosx-cocoa-x86_64 in this tutorial.

Before you install Hadoop on your Mac, you need make sure that:

1. You have Java and the latest JDK on your OS X system.
2. You have ssh on your OS X system.

## Step 1: Enable SSH to localhost
### Step 1.1: Remote Login
You need to enable Remote Login first. Open your **"System Preferences"**, then **"Sharing"**. Check **"Remote Login"** in **"Sharing"** panel.

### Step 1.2: SSH localhost
We will use the following two commands to enable ssh localhost without password:

`$:~ ssh-keygen -t rsa -P ""`

`$:~ cat $HOME/.ssh/id_rsa.pub >> $HOME/.ssh/authorized_keys`

(Use the default path $HOME/.ssh/id_rsa.pub, directly click **enter** after the first command)

## Step 2: Downloading and Installing Hadoop
### Step 2.1: Downloading Hadoop
You can use this [LINK](http://archive.apache.org/dist/hadoop/core/hadoop-0.20.2/hadoop-0.20.2.tar.gz) to download Hadoop-0.20.2.

### Step 2.2: Installing Hadoop
Unpack the **hadoop-0.20.2.tar.gz** in any directory you want, I put it in /usr/local/. Use the following command for unpacking:`tar -xzvf hadoop-0.20.2.tar.gz`.

You need to make sure that you are the owner of the directory you chose. You can use the following command to change the ownership of the directory, suppose that the user name of your Mac OS X is **user** :`chown -R user:user hadoop-0.20.2`.

## Step 3: Configuring Hadoop
There are four files that you need edit in this step.
### Step 2.1: Configuring hadoop-env.sh
The path of this file is: hadoop-0.20.2/conf/hadoop-env.sh.

You need to modify the Java Home path first at line 9. Uncomment the export JAVA_HOME line (line 9) and set it to: export JAVA_HOME=/Library/Java/Home.

Then you need modify the HADOOP_HEAPSIZE at line 15. Uncomment the export HADOOP_HEAPSIZE line (line 15) and set it to: export HADOOP_HEAPSIZE=2000.



