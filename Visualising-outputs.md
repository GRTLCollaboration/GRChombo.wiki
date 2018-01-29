Chombo outputs checkpoint and plot files in hdf5 format. There are several options for viewing and processing such files, but we generally use VisIt or yt.

## Using Visit

Download Visit to your local machine from:

https://wci.llnl.gov/simulation/computer-codes/visit/executables

For Mac and Windows there are installers, for Linux you should download the tar file, plus the "Visit Install Script" (in the bullets above the executable) and follow the instructions in "Visit Install Notes". The tar file for Ubuntu 14.04 seems to work on Ubuntu 16.04 too.

Assuming your hdf5 data is on a remote cluster, you have two options:

1. Download the hdf5 files to a local machine (or more likely onto an external hard drive connected to it, since the files are large) and run them directly there. (The command for copying files is scp).

2. Run Visit remotely by downloading **the same version** (ie, 1.12.3 etc) of Visit on the cluster and setting up a remote profile in Visit on your local machine (see below). This has the advantage that you can keep the data on the cluster, and use its (probably more powerful) compute power, although some clusters don't like you to run Visit on the login nodes as it can clog up the system for other users, and may have dedicated nodes for visualisation. You should check this with your local cluster administrator.

   (Note: The remote version should be the one with Mesa support for rendering without a display, otherwise you will have problems saving images and movies.)

### Setting up a remote host

To set up a remote host, launch VisIt on your local machine, then go to "Options->Host profiles". Click on "New Host" and configure it by setting:

* The Host nickname e.g. cosmos
* The remote hostname, e.g. cosmos.damtp.cam.ac.uk
* If you can run in parallel on the cluster nodes, set the max number of nodes and processors to use
* Path to visit installation (where you put it on the cluster), e.g. ~/visit
* Username (your username on the remote host), e.g. kclough
* Select "Tunnel data connections through ssh" and set the ssh command to "ssh -C"

VisIt can sometimes be "difficult" when it comes to getting it to remember the configuration. After you've configured the host, click "Apply", then click on the "i" button on the bottom-right of the main Visit window. Return to the host configuration dialog and hit "Export host" you should then see a confirmation that VisIt has saved it for you.

A useful tutorial on running VisIt in parallel in client server mode, where one needs to submit a batch job to reserve the compute nodes, can be found [here](https://www.youtube.com/watch?v=IPekLxRJxJ0). (Note that for this you need to download a version which includes parallel VisIt - ie redhat not ubuntu).

### Making a plot

VisIt has a GUI interface, so it is (sort of) intuitive. Opening a file should allow you to view the series of hdf5 outputs as a time series, without having to select any special options.

The most useful plots for our data are Pseudocolour plots, using the Operators->Slice operators to view a slice (adjust the intercept to the centre of the grid) and Operators->Elevate to make the plot 3D, but the things you can do with VisIt are pretty limitless.

There are VisIt tutorials which will help to discover all the functionality, see for example the ATPESC 2016 workshop which also has a youtube video:

http://www.visitusers.org/index.php?title=Short_Tutorial

See our tips for making good visualisations in [[Visualisation tips | Visualisation tips]]. Feel free to add to them!

## Using yt

yt is an alternative python based visualisation software which is very good for processing and analysing data. Instructions on downloading and using yt can be found here:

http://yt-project.org/doc/index.html

Here is a basic template for how to use it with our hdf5 files:
```python

    #load the packages required
    import matplotlib.pyplot as plt;
    import yt
    import numpy as np
    import time
    from matplotlib import pylab
    from scipy.interpolate import interp1d
    from scipy.optimize import fsolve
    from yt import derived_field
    #if you can support parallelism:
    #yt.enable_parallelism()

    #location of the data, select all hdf5 files beginning with Output_000
    location = "~/GRChombo/hdf5files/Output_000*"

    #Make some derived fields - NB these must be defined before data is loaded
    @derived_field(name = "radiusr", units = "cm")
    def _radiusr(field, data):
        center = dataset.domain_right_edge/2.0
        x = (data["x"] - center[0])
        y = (data["y"] - center[1])
        z = (data["z"] - center[2])
        return np.sqrt(x*x+y*y+z*z)

    @derived_field(name = "Integrand", units = "dimensionless")
    def _Integrand(field, data):
        NPScalar = data["NPScalar2Im"]**2.0 + data["NPScalar2Real"]**2.0
        return np.sqrt(NPScalar)
 
    @derived_field(name = "xxn", units = "dimensionless")
    def _xxn(field, data):
        center = dataset.domain_right_edge/2.0
        xx = (data["x"]-center[0])
        return xx/data["radiusr"]

    @derived_field(name = "yyn", units = "dimensionless")
    def _yyn(field, data):
        center = dataset.domain_right_edge/2.0
        yy = (data["y"]-center[1])
        return yy/data["radiusr"]

    @derived_field(name = "zzn", units = "dimensionless")
    def _zzn(field, data):
        center = dataset.domain_right_edge/2.0
        zz = (data["z"]-center[2])
        return zz/data["radiusr"]

    #Load the datasets
    setofdatasets = yt.load(location)

    fluxdata = []
    timedata = []
    timingdata = []

    #Loop through files
    for dataset in setofdatasets:
        # Output the stats
        dataset.print_stats()

        # Plot a variable, here chi the conformal factor
        plot1 = yt.SlicePlot(dataset, "z" , "chi", center=[32,32,32], width = 10)
        plot1.annotate_timestamp(corner='upper_left', draw_inset_box=True)
        plot1.save()

        #Calculate the flux from a surface on each slice and time how long it takes
        t0 = time.time()
        alldata =  dataset.all_data()
        surface = dataset.surface(alldata, "radiusr", 10.0)
        flux = surface.calculate_flux("xxn", "yyn", "zzn", "Integrand")
        t1 = time.time()
        fluxdata.append(flux)
        timedata.append(dataset.current_time)
        timingdata.append(t1-t0)

    #Print and plot the outputs
    print(timedata, fluxdata, timingdata)
    plt.plot(timedata, fluxdata, 'b-', lw=2)
    plt.savefig("NP2Scalar.pdf", dpi=600)
