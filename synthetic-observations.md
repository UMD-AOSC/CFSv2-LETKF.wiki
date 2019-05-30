Synthetic observations can be generated from a nature run using the `/util/scripts/genobs_ocn.py` and `/util/scripts/genobs_atm.py`. The location of the observatiosn is obtained by using real observations that are downloaded beforehand

## Downloading PREPBUFR data
Conventional atmospheric observations (rawinsondes, surface stations, atmospheric motion vectors, etc.) can be downloaded with the `get_ncepobs.sh` script. To download one month worth of data, and convert into the [[format required by the LETKF|LETKF Obs format]] :

```
./letkf-gfs/util/get_ncepobs.sh EMAIL PASSWD 20100101 20100201
```

where `EMAIL` and `PASSWD` are for an account on http://rda.ucar.edu

The resulting downloads will be placed in `/DATA/obs/atm_prepbufr`

## Downloading ocean profiles
Ocean profiles already processed into the LETKF must be obtained elsewhere (email me, tsluka@umd.edu)

## Generating synthetic observations
Running the following lines will read in the real observations and use their locations and error estimates. It will then read in the nature run and generate observations at the same locations. Gaussian noise with a standard deviation identical to that of the real observation error estimate are then added.


```
./util/scripts/genobs_atm.py DATA/nature DATA/obs/atm_prepbufr 2010010100 2010020100 DATA/obs/synthetic/atm

./util/scripts/genobs_ocn.py DATA/nature DATA/obs/ocn_ts_profs 2010010100 2010020100 DATA/obs/synthetic/ocn
```

This will create observations every 6 hours. For the ocean, it does this by taking the daily binned locations and using 1/4 of them for each 6 hour period.

**Next step in _Weakly-Coupled OSSE_: [[initializing experiments]]** 