Dask-distributed for Using dask with Tensorflow

dask-tensorflow is a library which integrates Dask and tensorflow to launch tensorflow clusters via Dask. Tensorflow servers and workers are launched on each Dask worker and data transfer on/among workers are done through tensor Queues . These are accessible directly as _tensorflow_server_ and _tensorflow_queue_ attributes on the workers.(*Setting dask-tensorflow on clusters requires GLIBC dependency from the side of the cluster.*)

While tensorflow remains responsible for all the actual training and scoring, Dask can be used to handle everything else viz., preparing data for tf workers, setting up tf workers as long running tasks and gathering results from tf network. Typically Dask workers can be setup as long running tasks serving Tensorflow computations.

Blob Detection: 
 Blobs are bright on dark or dark on bright regions in an image. One of the requirements in identifying seals on pack-ice images require the use of blob detectors to identify their presence. Determinant of Hessian (DoH) approach detects blobs by finding maximas in the matrix of the Determinant of Hessian of the image. This adds another layer of function to the image. 

Running using dask-drmaa and sbatch script
 Dask-drmaa library submits jobs to the slurm scheduler


| Images  | Time to Completion |
| ------------- | ------------- |
|  16 | 0.01142811  |
|  32 | 0.02549696  |
|  64 | 0.04961895 |
|  128 | 0.09966307 |
|  256 | 0.18912008 |
|  512 | 0.372389078|
|  1024 |0.697139978 |

![Images Vs TTC](https://github.com/Nitha94/dask-applications/blob/master/dask_plot.png)









 

