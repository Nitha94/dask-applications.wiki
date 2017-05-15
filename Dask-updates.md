Dask-distributed for Using dask with Tensorflow

dask-tensorflow is a library which integrates Dask and tensorflow to launch tensorflow clusters via Dask. Tensorflow servers and workers are launched on each Dask worker and data transfer on/among workers are done through tensor Queues . These are accessible directly as _tensorflow_server_ and _tensorflow_queue_ attributes on the workers.(*Setting dask-tensorflow on clusters requires GLIBC dependency from the side of the cluster.*)

 

