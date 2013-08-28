This tutorial will give the steps for installing and testing GraphLab.

Before you install GraphLab on your Cluster, you need make sure that:

    1. You ssh from one node of your cluster to every node of your cluster without password. This is required by distributed GraphLab.


## Step 1: Downloading and Installing GraphLab
### Step 1.1: Downloading GraphLab
You can use this git command to clone GraphLab's repository from GitHub: `git clone https://github.com/graphlab-code/graphlab`.

You will get a source code folder named `graphlab`.

### Step 1.2: Installing GraphLab

In the top level of GraphLab (the folder named `graphlab`), run this command for configuration: `./configure`.

This `configure` command will create two sub-directories under graphlab, `graphlab/release/` and `graphlab/debug/`. `cd` into either of these directories and running make will build the release or the debug versions respectively. Note that this will compile all of GraphLab, including all toolkits. Since some toolkits require additional dependencies (for instance, the Computer Vision toolkit needs OpenCV), this will also download and build all optional dependencies.

GraphLab officially recommend using make’s parallel build feature to accelerate the compilation process. For instance: `make -j 4` will perform up to 4 build tasks in parallel. When building in release/ mode, GraphLab does require a large amount of memory to compile with the heaviest toolkit requiring 1GB of RAM. Suppose that K is the amount of memory you have on your machine in GB, `R` in this command `make -j R` should not exceed K.

Alternatively, if you know exactly which toolkit you want to build, cd into the toolkit’s sub-directory and running make, will be significantly faster as it will only download the minimal set of dependencies for that toolkit. We will test `Collaborative Filtering` in this tutorial, so we need change the directory to `Collaborative Filtering`, then `make` it:
```
cd release/toolkits/collaborative_filtering
make -j4
```

We will build only the `Collaborative Filtering` toolkit and will not need to obtain OpenCV, Eigen, etc used by the other toolkits.





## Step 2: Testing Spark
We are ready for testing now.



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