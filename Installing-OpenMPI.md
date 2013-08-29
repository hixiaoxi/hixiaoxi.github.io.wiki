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
We need set OPENMPI_HOME and LD_LIBRARY_PATH before testing OpenMPI and GraphLab. Here is my setting:
```
export OPENMPI_HOME=/files2/scratch/xiling/openmpi-1.7.2-installed
export PATH=$OPENMPI_HOME/bin:$PATH
export LD_LIBRARY_PATH=$OPENMPI_HOME/lib:$LD_LIBRARY_PATH
```

### Step 1.4: Copy openmpi-1.7.2-installed
We have installed OpenMPI in one node of cluster. What we need do in this step is `scp` our whole `openmpi-1.7.2-installed` folder to other node of the cluster. Make sure that the path of `openmpi-1.7.2-installed` in each node of cluster is the same one.

Then you are ready to test GraphLab distributed. Please refer step 3.3 in this [tutorial](https://github.com/hixiaoxi/hixiaoxi.github.io/wiki/Installing-and-Testing-GraphLab).
