## Update codes and CFS fixed files
### Codes
`fetch/merge` the branch `Aaditya` (The latest commit should be `cc1fd42` by running `git log`).
Ensure the following positions are correct:
1. `run_fcst`: `for y in range(1956,**2013**+1):`
2. `letkf-mom/obs/obsop.f90`: `DO_REMOVE_65N = **.false.**`
If they don't show the values here, then your branch `Aaditya` is not up-to-date.

### Fixed files
Copy CO2 files required by CFS

## locations of resources
### obs

### ensemble members

### configuration files

## run the baseline experiments

### copy the initial ensembles

### run the experiment