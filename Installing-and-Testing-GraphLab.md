This tutorial will give the steps for installing and testing GraphLab.

Before you install GraphLab on your Cluster, you need make sure that:

    1. You can ssh from one node of your cluster to every node of your cluster without password. This is required by distributed GraphLab.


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

We will only build the `Collaborative Filtering` toolkit and will not need to obtain OpenCV, Eigen, etc used by the other toolkits.


We are ready for testing local version of GraphLab now.


## Step 2: Testing GraphLab Locally
We will test `Collaborative Filtering` in this step.

At the top level folder of graphlab, we need change our directory to `Collaborative Filtering` by this command: `cd release/toolkits/collaborative_filtering`.

You need download the test files: smallnetflix_mm.train and smallnetflix_mm.validate and save them inside a directory called `smallnetflix/` under folder `collaborative_filtering`. So the whole path of `smallnetflix` is `release/toolkits/collaborative_filtering/smallnetflix`.

You can use these two commands to download the test file and save them under `smallnetflix`:
```
wget http://www.select.cs.cmu.edu/code/graphlab/datasets/smallnetflix_mm.train
wget http://www.select.cs.cmu.edu/code/graphlab/datasets/smallnetflix_mm.validate
```

Then under folder `graphlab/release/toolkits/collaborative_filtering`, run this command for testing `Collaborative Filtering`: `./als smallnetflix/ --max_iter=5 --lambda=0.065 --ncpus=8`.

Above `als` command will run collaborative filtering Alternating Least Squares (ALS) algorithm, compare the result with `smallnetflix_mm.validate`, and delete all output file at last.

If you want to check some recommendation, you can create a file named `smallnetflix_mm.predict` with the recommended items you want and save `smallnetflix_mm.predict` under folder `smallnetflix`. For example, if we want to know the rating of item `1` from user `135`, our `smallnetflix_mm.predict` will be:
```
135 1
```

Then we run this command under folder `graphlab/release/toolkits/collaborative_filtering` for `collaborative filtering` with output: 
```
./als smallnetflix/ --max_iter=5 --lambda=0.065 --ncpus=4 --prediction=predication/predication
```
NOTE: you need to create a folder named `predication` under this path `graphlab/release/toolkits/collaborative_filtering/`

After running the algorithm, the rating of item `1` from user `135` will be in the file named `predication_2_of_2` under `graphlab/release/toolkits/collaborative_filtering/predication`.

The content of `predication_2_of_2` will be:
```
135	1	3.92686
```

`3.92686` is the rating computed by algorithm.

## Step 3: Testing GraphLab Distributed

OpenMPI or MPICH2 is required for running GraphLab distributed. Please refer [Installing OpenMPI](https://github.com/hixiaoxi/hixiaoxi.github.io/wiki/Installing-OpenMPI) for details.

### Step 3.1: Create ~/machies
You need create a host file named `machines` under your own home directory `~` in each node of the cluster. Here is my `~/machines`:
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

You can also use IP address in `~/machines`:
```
10.1.1.242
10.1.1.243
10.1.1.244
10.1.1.245
10.1.1.246
10.1.1.247
10.1.1.248
10.1.1.249
10.1.1.250
10.1.1.251
```
**NOTE:**make sure that each node of cluster has the `~/machines` file. Also make sure that you can `ssh` from any node of cluster to other node of cluster without password.
### Step 3.2: Copy GraphLab

We have installed GraphLab in one node in the earlier part of this tutorial. What we need do in this step is scp the whole `graphlab` folder to other node of the cluster. Make sure that the path of `graphlab`in each node of cluster is the same one.

### Step 3.3: Testing ALS distributed
Under the top level of `graphlab`, run the following command to test ALS distributed:

```
/files2/scratch/xiling/openmpi-1.7.2-installed/bin/mpiexec -n 2 -hostfile ~/machines release/toolkits/collaborative_filtering/als  --matrix release/toolkits/collaborative_filtering/smallnetflix/ --max_iter=3 --ncpus=1 --minval=1 --maxval=5 --predictions=out_file
```

Make sure you have `smallnetflix` folder, please refer Step 2 in this tutorial.




The algorithms:
```
./sparse_als --matrix=original/ --max_iter=5 --lambda=0.065 --ncpus=4 --prediction=predication/predication

./svdpp --matrix=original/ --max_iter=5 --lambda=0.065 --ncpus=4 --prediction=predication/predication
```

```
cat predication_1_of_2 >> predication
cat predication_2_of_2 >> predication

sort -g -k 3 -r predication > sorted_predication
```
Find line 500 - line 540:
```
1. sed -n '500,540p' sorted_predication.readable 
2. cat sorted_predication.readable | tail -n +500 | head -n 40 
3. cat sorted_predication.readable | head -n 540 | tail -n +500 
```