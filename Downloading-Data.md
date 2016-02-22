**Previous step in _Getting Started_: [[Compiling]]**

## CFSR Data
CFSR data is needed as initial conditions for ensembles, verification, and as boundary conditions (ozone, etc) for model runs. The atmosphere files can be downloaded as one of two resolutions, **T126** and/or **T382**, before being converted to **T62, T126, T190, T382, T574, T1148**. The ocean initial conditions can be downloaded only as 0.5 degree resolution.

For example, to retreive the CFSR data needed for a T62 one month run (which consists of the ocean at the initial date, and atmosphere at every 6 hour throughout the run) of the CFS starting from Jan 1, 2010, run:
```
./util/scripts/cfsr_get --start 2010010100 --end 2010020100 --atm
./util/scripts/cfsr_get --start 2010010100 --ocn 
./util/scripts/cfsr_chgres --start 2010010100 --end 2010020100 --ares 62
```

The resulting files will be downloaded to ``./DATA/CFSR``

**Next step in _Getting Started_: [[Nature Run]]**