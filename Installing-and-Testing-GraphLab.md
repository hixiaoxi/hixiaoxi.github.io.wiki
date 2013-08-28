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