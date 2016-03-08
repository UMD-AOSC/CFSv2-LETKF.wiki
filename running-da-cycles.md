**Previous step in _Weakly-Coupled OSSE_: [[Initializing Experiments]]**

The `slurm_cycle` script can be used on a SLURM based supercomputer, such as DT2. For systems using other scheduling systems you'll have to develop your own script, though this should serve as a guide

## DA cycle scripts
The following scripts are called in order, waiting for the previous to finish before continuing.

### run_cycle_ensmem
* calls `run_fcst` to generate either a 6hr / 9hr forecast, with output at 6hr / every-hour, depending on if 3D / 4D LETKF is desired. Forecasts are placed in the `/gues/xxx/` folders of the experiment directory
* converts the atmospheric spectral output files into a gridded file the subsequent steps can use
* Runs the ocean observation operator, placing the observational departures in the `/obsop` directory of the experiment
* *this script should be run in parallel for each ensemble member*

### run_cycle_atmObsop
* Runs the atmospheric observation operator. This is required to be a separate step from `run_cycle_ensmem` because the mean ensemble pressure field is required, and so completion of all `run_cycle_ensmem` jobs needs to happen before this can run. Output is placed in the `/obsop` directory of the experiment

### run_cycle_atmDA / run_cycle_ocnDA
* uses the forecasts in `/guess/xxx/` and observation increments in `/obsop/` of the experiment directory to perform the data assimilation, placing the results in `/anal/` and also calculating the guess mean and spread placing them in `/gues/mean` and `/gues/sprd`.
* *These two scripts can be run in parallel*


## Example
This example shows what scripts should be called to execute a single step of the DA cycle. It creates an analysis at `2010-01-01 06Z` by using the analysis at `2010-01-01 00Z`, running a 6hr forecast, and performing weakly-coupled data assimilation. Take note that all the dates here are the dates **from which** the forecast is being run. The script needs to wait for each of the following steps to complete before beginnig the next step.

1. run `run_cycle_ensmem ../DATA/exp 2010010100 X --ares 62 --3d --oobs ../DATA/obs/synthetic/ocn` for each ensemble member where `X` is the 3 digit ensemble number, from `001` to the number of members. This should be run in parallel for each ensemble member.
2. run `run_cycle_atmObsop ../DATA/exp 2010010100 --3d --aobs ../DATA/obs/synthetic/atm`
3. Perform the data assimilation, these can be run in parallel
 * `run_cycle_atmDA ../DATA/exp 2010010100 --ares 62 --aobs`
 * `run_cycle_ocnDA ../DATA/exp 2010010100 --ares 62 --oobs`
4. Delete old ensemble members
 * in `../DATA/exp/gues/xxx/`
 * in `../DATA/exp/anal/xxx/`
 * in `../DATA/exp/obsop/`

The date would be incremented by 6 hours and repeated.
