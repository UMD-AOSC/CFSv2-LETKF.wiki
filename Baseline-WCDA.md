## Update codes and CFS fixed files
### Codes
`fetch/merge` the branch `Aaditya` (The latest commit should be `cc1fd42` by running `git log`).
Ensure the following positions are correct:

1. `run/run_fcst`: `for y in range(1956,2013+1):`
2. `letkf-mom/obs/obsop.f90`: `DO_REMOVE_65N = .false.`

If they don't show the values here, then your branch `Aaditya` is not up-to-date.

### Fixed files

We need CO2 files after 2010. If you have copied CFS fixed files to your own directory before, enter the directory `CFSv2-LETKF.data/fix/fix_am` and copy latest CO2 files

`cp /backup2/cheng/shared/CFSv2-LETKF.data/fix/fix_am/global_co2historicaldata_201* .`

If you haven't copied fixed files, you can simply copy the whole directory

`cp -r /backup2/cheng/shared/CFSv2-LETKF.data your_desired_location`


## locations of resources
### obs
Currently I have put obs from 0000UTC Jan 1 to 1800UTC Mar 3 in 2010. 
1. atm obs: `/backup2/chen/shared/`
2. ocn obs: `/backup2/chen/shared/`

### analysis ensembles
One full cycle in each month is saved. 

| cycle saved |
|------|
|2010010100|

### configuration files

## run the baseline experiments

### copy the initial ensembles

### run the experiment