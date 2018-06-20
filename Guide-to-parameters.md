Although many of the parameters in the `params.txt` file are self explanatory and, particularly in the `ScalarField` example, are commented, this page will aim to provide a comprehensive description of all the non-problem-specific parameters available in the existing examples. More detailed information about load balancing is provided on the [[performance optimisation | Performance optimisation]] page.

For the purposes of this page, we will refer to the [params.txt](https://github.com/GRChombo/GRChombo/blob/master/Examples/ScalarField/params.txt) file from the `ScalarField` example at commit [8e59d2c](https://github.com/GRChombo/GRChombo/commit/8e59d2c68d73b1ce630ac7018a8a48fdfa409f65)

### Output
* `verbosity` can be set to 0, 1, 2,... . Generally, the higher it is set, the more information is outputted to the `pout` file from each MPI rank (or just `stdout` if running in serial). GRChombo currently does not do anything different above 2 but the underlying Chombo library may output more up to 5.
* `chk_prefix` and `plot_prefix` are the directory and filename prefixes for the outputted checkpoint and plot hdf5 files respectively. 
   * Each checkpoint/plot filename prefix will be appended with a 6 digit number corresponding to the time step on the coarsest level, the number of spatial dimensions (which should be 3 for these examples) and the hdf5 file extension. For example if the prefix is set to `ScalarField_`, then a checkpoint file from the 10th coarse time step will have name `ScalarField_000010.3d.hdf5`.
   * If a directory is not explicitly specified, then files will be outputted to the directory in which the binary has been executed. Generally, when running on a cluster, you'll want to change it to some local scratch storage or a space with fast I/O. Refer to your cluster documentation/administrator for help with this.
   * Note that Unix style relative paths, for example `../filename_prefix_`, will probably not work and you should use absolute paths.
* If you need to restart a run from a checkpoint file for whatever reason (usually because you ran out of time or the system crashed), uncomment (remove the `#`) before `restart_file` and set it to the full checkpoint filename (including the absolute path if different from where the binary is executed).

### Grid setup
* `N1`, `N2` and `N3` are the number of cells on the coarsest level along each dimension. Note that this needs to be a multiple of the `block_factor` (minimum box size). For general 3-dimensional problems, you'll probably want to set them to the same value but for problems that are essentially 2 or 1-dimensional dynamically, you can set different values appropriately.
* `L` is the coordinate length of the longest side of the grid. The spatial step size `dx` on the coarsest level is `L`/`Nmax` where `Nmax` is the maximum of `N1`, `N2` and `N3`. Note that `dx` is the same along each dimension.

### Regridding and Levels
* For more information on GRChombo's mesh refinement algorithm, see §3.1.2 of [[ Katy Clough's PhD thesis | https://arxiv.org/abs/1704.06811 ]].
* `regrid_threshold` is the minimum change across a cell in the conformal factor, chi, which tags it for refinement.
* In this example, there are other tagging criterions: `regrid_threshold_K` and `regrid_threshold_phi` tag cells based on the change in the trace of the extrinsic curvature, K, and the scalar field, phi, respectively.
* `max_level` is the maximum number of refinement levels above the coarsest level, so there are `max_level` + 1 levels in total.
* `regrid_interval` is the number of time steps to wait before tagging/regridding occurs on each level. On coarser levels, you don't need to regrid as frequently and for almost static problems, you may not even need to regrid at all (set `regrid_interval` to 0 0 0 ...), since the mesh is always refined initially anyway.
* `ref_ratio` is the ratio of the spatial step size between levels. This should just be left as 2 2 2 ... as it's possible there are parts of the code which won't work with other values. Note that `max_level` + 1 values are needed.
* `max_grid_size` is the maximum length (along a dimension) of a box on a level in terms of the number of cells. This should definitely be greater than or equal to 8 and probably around 16 or 32 but no larger.
* `block_factor` is the minimum length (along a dimension) of a box on a level in terms of the number of cells. This should ideally be a multiple of the vector width for doubles e.g. 8 for AVX-512 and probably shouldn't be smaller.
* You may want to set `max_grid_size` and `block_factor` to the same value so that you know exactly how large each box is going to be. This will make it easier to optimise [[ load balancing | https://github.com/GRChombo/GRChombo/wiki/Performance-optimisation#load-balancing ]].


