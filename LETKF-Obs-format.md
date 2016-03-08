The observation files used by the LETKF are given by the following structure. The files are saved as a FORTRAN format(first and last integer is the record size), native endian, all floating point numbers (even the ID's)

## Observation record format
| record|   |
|---|---|
|1|**variable type** *(see below)*|
|2|**longitude** (degrees) *The range here doesn't matter, LETKF will map everything to a 0 to 360 range*|
|3|**latitude** (degrees)|
|4|**depth/height** (meters/pressure)|
|5|**obs value**|
|6|**obs error**|
|7|**platform type** *(see below)*|
||...Following are only used in files after processed by the observation operator...|
|8|**time relative to analysis** (hours) *Not currently used*|
|9|**model value in observation space** i.e. $y_b=H(x)$|
|10|**valid flag** (1=valid, 0=invalid)|


##Variable type (column 1)

###Atmospheric Observations
Only Ps, T, q, u, and v are currently being assimilated

|ID |type |unit|
|---|---|---|
| ***2D (11xx)***| | |
|1100|Ps|(mb)|
|1110|rain| |
|***3D (12xx)***| ||
|1210| T |(K)|
|1211| Tv ||
|1220| q | (g/g)|
|1211| rh | |
|1250| U | (m/s)|
|1251| V (m/2)|

###Ocean Observations
Only T and S are currently being assimilated

|ID|type|units|
|---|---|---|
|***2D (21xx)*** | | |
|2100|SSH||
|2101|eta||
|2110|SST||
|2120|SSS||
|***3D (22xx)*** | | |
|2210|T| (C, potential temp)|
|2220|S|(PSU)|
|2250|U||


##Platform Type
Atmospheric observations are also identified by their platform of origin. This information is not normally used within the LETKF, but can be if special localization is required (e.g. only assimilating scatterometer data into the ocean, for instance)

### Atmospheric Observations

|used|ID|WMO type|description|
|---|---|---|---|
|X| 1|ADPUPA|Upper air, rawinsondes|
| | 2| AIRCAR| |
| | 3| AIRCFT| |
|X| 4| SATWND|satellite motion vectors for wind |
|X| 5| PROFLR|vertical wind profiler|
|X| 6| VADWND|vertical radar profile for wind|
| | 7| SATEMP| |
|X| 8| ADPSFC|land surface stations|
|X| 9| SFCSHP|ocean surface stations|
| |10| SFCBOG| |
| |11| SPSSMI| |
| |12| SYNDAT| |
| |13| ERS1DA| |
| |14| GOESND| |
| |15| QKSWND| |
| |16| MSONET| |
| |17| SPGIPW| |
| |18| RASSDA| |
|X|19| WDSATR|satellite scatterometer, (u,v over ocean)|
| |20| ASCATW| |
| |21| TMPAPR| |


### Ocean observations
Platform type is not currently being used for ocean observations