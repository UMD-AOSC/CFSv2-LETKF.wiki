##Config files
The first step in compiling is to setup the configuration files in the in the config/ directory. The following 
files are needed:

* `makefile.mk` - specifies the compiler options used during the build process
* `setenv.sh` - specifies the environemnt and modules loaded, used during the build process as well as when running the model or scripts. user must run `source setenv.sh` in any new bash shell when run running or compiling the CFS.

These files need to exist by creating a symbolic link to one of the other existing machine depenent files (or by creating new ones using the exising files as a guide). E.g, on the Deepthought 2 computer, run the following from within `config/`:

```
ln -s makefile.dt2_intel.mk makefile.mk
ln -s setenv.dt2_intel.sh setenv.sh
```

####Number of processors
The ``NPROC_OM`` and ``NPROC_AM`` environment variables in ``setenv.sh`` are responsible for determining the number of cores for the CFS. As configured for DT2, the coupler and ocean model run on one node using 1 and 19 cores, respectively, and the atmosphere model runs with 20 cores on another node. These setting will depend on the computer being used, but in general you'll want to make sure there are enough cores for the ocean model, if it has too few errors might occur.


##Building CFS
To build the CFS (assuming using a bash shell):

* setup the environment by running `source config/setenv.sh`
* from within `lib-ncep/` run `make`. This will produce several files within `lib-ncep/lib/` and several folders within `lib-ncep/incmod/`
* from within `cfs` run `make`
* from within `util` run `make`

Check to make sure the following end files are produced in `cfs/bin/` (The first 3 being the main CFSv2 files, and the rest are supporting files used in post or pre processing)

* `cfs_ocean_mom4ice` - coupled MOM ocean model
* `global_fcst` - Coupled GFS atmospheric model
* `cfs_mlc_coupler` - Model coupler
* `global_sfchdr`
* `global_sighdr`
* `global_cycle`
* `global_chgres`

Check to make sure the following end files are produced in `util/bin/`

* `grd2ss`
* `grdctl`
* `ss2grd`
* `ss2grdp`
* `sscycle`
* `sscycle2`

NOTE: using `make` in parallel build mode (i.e. `make -j n`) should work for most of the components. However, the original make files for some of the components (especially the GFS) do not have the dependencies defined correctly, so if there are build errors try rerunning make without parallel mode.

**Next step in _Getting Started_: [[Downloading Data]]**