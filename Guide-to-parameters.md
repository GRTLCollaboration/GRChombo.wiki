Although many of the parameters in the `params.txt` file are self explanatory and, particularly in the `ScalarField` example, are commented, this page will aim to provide a comprehensive description of all the non-problem-specific parameters available in the existing examples. More detailed information about load balancing is provided on the [[performance optimisation | Performance optimisation]] page.

For the purposes of this page, we will refer to the [params.txt](https://github.com/GRChombo/GRChombo/blob/master/Examples/ScalarField/params.txt) file from the `ScalarField` example at commit [8e59d2c](https://github.com/GRChombo/GRChombo/commit/8e59d2c68d73b1ce630ac7018a8a48fdfa409f65)

### Output
* `verbosity` can be set to 0, 1, 2,... . Generally, the higher it is set, the more information is outputted to the `pout` file from each MPI rank (or just `stdout` if running in serial). GRChombo currently does not do anything different above 2 but the underlying Chombo library may output more up to 5.
* `chk_prefix` and `plot_prefix` are the directory and filename prefixes for the outputted checkpoint and plot hdf5 files respectively. 
   * Each checkpoint/plot filename prefix will be appended with a 6 digit number corresponding to the time step on the coarsest level, the number of spatial dimensions (which should be 3 for these examples) and the hdf5 file extension. For example if the prefix is set to `ScalarField_`, then a checkpoint file from the 10th coarse time step will have name `ScalarField_000010.3d.hdf5`.
   * If a directory is not explicitly specified, then files will be outputted to the directory in which the binary has been executed. Generally, when running on a cluster, you'll want to change it to some local scratch storage or a space with fast I/O. Refer to your cluster documentation/administrator for help with this.
   * Note that Unix style relative paths, for example `../filename_prefix_`, will probably not work and you should use absolute paths.
* If you need to restart a run from a checkpoint file for whatever reason (usually because you ran out of time or the system crashed), uncomment (remove the `#`) before `restart_file` and set it to the full checkpoint filename (including the absolute path if different from where the binary is executed).

###