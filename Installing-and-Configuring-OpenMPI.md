We need install and configure `OpenMPI` for `GraphLab` on cluser. `GraphLab` requires `OpenMPI` version `1.4` or `1.7.2`.

## Step 1: Downloading and Installing OpenMPI
### Step 1.1: Downloading
You can use this [link](www.open-mpi.org/software/ompi/v1.7/downloads/openmpi-1.7.2.tar.gz) to download OpenMPI 1.7.2 (www.open-mpi.org/software/ompi/v1.7/downloads/openmpi-1.7.2.tar.gz).

### Step 1.2: Installing
Unpack the `openmpi-1.7.2.tar.gz` in any directory you want. Use the following command for unpacking:`tar -xzvf openmpi-1.7.2.tar.gz`.

Under the top level folder of `openmpi-1.7.2`, use the following three commands for configure and install OpenMPI:
```
./configure --prefix=/ANY_PATH_YOU_WANT/openmpi-1.7.2-installed
make all
make install
```
This will install OpenMPI in the directory that you set in the configure command: `/ANY_PATH_YOU_WANT/openmpi-1.7.2-installed`


### Step 1.3: Setting Environment Variables

We need set HADOOP_HOME and MAHOUT_HOME before testing.
```
export HADOOP_HOME=/tmp/hadoop-1.1.2
export PATH=$HADOOP_HOME/bin:$PATH

export MAHOUT_HOME=/tmp/mahout-distribution-0.8
export PATH=$MAHOUT_HOME/bin:$PATH
```

## Step 2: Testing Mahout