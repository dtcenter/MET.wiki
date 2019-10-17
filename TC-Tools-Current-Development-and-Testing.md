# Sample TC-RMW Output

```
netcdf tc_rmw_dev_test_out {
dimensions:
	range = 100 ;
	azimuth = 180 ;
	track_point = UNLIMITED ; // (3 currently)
	pressure = 6 ;
	track_line = 9 ;
variables:
	float range(range) ;
		range:long_name = "range" ;
		range:units = "kilometers" ;
		range:standard_name = "range" ;
	float azimuth(azimuth) ;
		azimuth:long_name = "azimuth" ;
		azimuth:units = "degrees_clockwise_from_north" ;
		azimuth:standard_name = "azimuth" ;
	double lat(range, azimuth, track_point) ;
		lat:long_name = "latitude" ;
		lat:units = "degrees_north" ;
		lat:standard_name = "latitude" ;
	double lon(range, azimuth, track_point) ;
		lon:long_name = "longitude" ;
		lon:units = "degrees_east" ;
		lon:standard_name = "longitude" ;
	uint64 valid_time(track_point) ;
		valid_time:long_name = "valid_time" ;
		valid_time:units = "yyyymmddhh" ;
		valid_time:standard_name = "valid_time" ;
	float pressure(pressure) ;
		pressure:long_name = "pressure" ;
		pressure:units = "millibars" ;
		pressure:standard_name = "pressure" ;
	double PRMSL(range, azimuth, track_point) ;
		PRMSL:long_name = "Pressure Reduced to MSL" ;
		PRMSL:units = "Pa" ;
	double RH(range, azimuth, pressure, track_point) ;
		RH:long_name = "Relative Humidity" ;
		RH:units = "%" ;
	double TMP(range, azimuth, pressure, track_point) ;
		TMP:long_name = "Temperature" ;
		TMP:units = "K" ;
	double UGRD(range, azimuth, pressure, track_point) ;
		UGRD:long_name = "U-Component of Wind" ;
		UGRD:units = "m/s" ;
	double VGRD(range, azimuth, pressure, track_point) ;
		VGRD:long_name = "V-Component of Wind" ;
		VGRD:units = "m/s" ;
	double tangential_wind(range, azimuth, pressure, track_point) ;
		tangential_wind:long_name = "Tangential-Component of Wind" ;
		tangential_wind:units = "m/s" ;
	double radial_wind(range, azimuth, pressure, track_point) ;
		radial_wind:long_name = "Radial-Component of Wind" ;
		radial_wind:units = "m/s" ;
	string TrackLines(track_line) ;
	float Lat(track_point) ;
		Lat:long_name = "Track Point Latitude" ;
		Lat:units = "degrees_east" ;
		Lat:standard_name = "latitude_track" ;
	float Lon(track_point) ;
		Lon:long_name = "Track Point Longitude" ;
		Lon:units = "degrees_north" ;
		Lon:standard_name = "longitude_track" ;
	float RMW(track_point) ;
		RMW:long_name = "Radius of Maximum Winds" ;
		RMW:units = "nautical_miles" ;
		RMW:standard_name = "radius_max_wind" ;
}
```

```
TrackLines =
    "AL, 14, 2016092900, 03,  fv3, 141, 233N,  760W,  73,  974, XX,  34, NEQ, 0133, 0147, 0082, 0116, 1006,  292,  28,   0,   0,    ,   0,    ,   0,   0,           ,  ,   ,    ,   0,   0,   0,   0,       THERMO PARAMS,     -35,    1378,    1919, N, 10, DT, -999", 
    "AL, 14, 2016092900, 03,  fv3, 141, 233N,  760W,  73,  974, XX,  50, NEQ, 0072, 0071, 0048, 0049, 1006,  292,  28,   0,   0,    ,   0,    ,   0,   0,           ,  ,   ,    ,   0,   0,   0,   0,       THERMO PARAMS,     -35,    1378,    1919, N, 10, DT, -999", 
    "AL, 14, 2016092900, 03,  fv3, 141, 233N,  760W,  73,  974, XX,  64, NEQ, 0028, 0038, 0037, 0000, 1006,  292,  28,   0,   0,    ,   0,    ,   0,   0,           ,  ,   ,    ,   0,   0,   0,   0,       THERMO PARAMS,     -35,    1378,    1919, N, 10, DT, -999", 
    "AL, 14, 2016092900, 03,  fv3, 144, 239N,  759W,  71,  972, XX,  34, NEQ, 0142, 0142, 0079, 0115, 1004,  120,  35,   0,   0,    ,   0,    ,   0,   0,           ,  ,   ,    ,   0,   0,   0,   0,       THERMO PARAMS,     -28,    1457,    1934, N, 10, DT, -999", 
    "AL, 14, 2016092900, 03,  fv3, 144, 239N,  759W,  71,  972, XX,  50, NEQ, 0073, 0073, 0045, 0057, 1004,  120,  35,   0,   0,    ,   0,    ,   0,   0,           ,  ,   ,    ,   0,   0,   0,   0,       THERMO PARAMS,     -28,    1457,    1934, N, 10, DT, -999", 
    "AL, 14, 2016092900, 03,  fv3, 144, 239N,  759W,  71,  972, XX,  64, NEQ, 0043, 0036, 0000, 0038, 1004,  120,  35,   0,   0,    ,   0,    ,   0,   0,           ,  ,   ,    ,   0,   0,   0,   0,       THERMO PARAMS,     -28,    1457,    1934, N, 10, DT, -999", 
    "AL, 14, 2016092900, 03,  fv3, 147, 244N,  759W,  78,  971, XX,  34, NEQ, 0156, 0144, 0074, 0145, 1007,  204,  32,   0,   0,    ,   0,    ,   0,   0,           ,  ,   ,    ,   0,   0,   0,   0,       THERMO PARAMS,     -64,    1702,    2160, N, 10, DT, -999", 
    "AL, 14, 2016092900, 03,  fv3, 147, 244N,  759W,  78,  971, XX,  50, NEQ, 0087, 0081, 0047, 0069, 1007,  204,  32,   0,   0,    ,   0,    ,   0,   0,           ,  ,   ,    ,   0,   0,   0,   0,       THERMO PARAMS,     -64,    1702,    2160, N, 10, DT, -999", 
    "AL, 14, 2016092900, 03,  fv3, 147, 244N,  759W,  78,  971, XX,  64, NEQ, 0038, 0048, 0033, 0040, 1007,  204,  32,   0,   0,    ,   0,    ,   0,   0,           ,  ,   ,    ,   0,   0,   0,   0,       THERMO PARAMS,     -64,    1702,    2160, N, 10, DT, -999" ;
```

# Proposed RMW-Analysis Config Options

## RMW-Analysis Track Filter
[ATCF Format](https://www.nrlmry.navy.mil/atcf_web/docs/database/new/abrdeck.html)

```
//
// Storm identifiers
//
storm_id = [];

//
// Basins
//
basin = [];

//
// Cyclone numbers
//
cyclone = [];

//
// Storm names
//
storm_name = [];

//
// Valid model time window
//
valid_beg = "";
valid_end = "";

...
```

# Proposed RMW-Analysis Output
```
netcdf rmw_analaysis_dev_test_out {
dimensions:
	range = 100 ;
	azimuth = 180 ;
	pressure = 6 ;
variables:
	float range(range) ;
		range:long_name = "range" ;
		range:units = "kilometers" ;
		range:standard_name = "range" ;
	float azimuth(azimuth) ;
		azimuth:long_name = "azimuth" ;
		azimuth:units = "degrees_clockwise_from_north" ;
		azimuth:standard_name = "azimuth" ;
	float pressure(pressure) ;
		pressure:long_name = "pressure" ;
		pressure:units = "millibars" ;
		pressure:standard_name = "pressure" ;
	double PRMSL_min(range, azimuth) ;
		PRMSL_min:long_name = "Minimum Pressure Reduced to MSL" ;
		PRMSL_min:units = "Pa" ;
	double PRMSL_max(range, azimuth) ;
		PRMSL_max:long_name = "Maximum Pressure Reduced to MSL" ;
		PRMSL_max:units = "Pa" ;
	double PRMSL_mean(range, azimuth) ;
		PRMSL_mean:long_name = "Mean Pressure Reduced to MSL" ;
		PRMSL:units = "Pa" ;
	double PRMSL_stdev(range, azimuth) ;
		PRMSL_mean:long_name = "Standard Deviation Pressure Reduced to MSL" ;
		PRMSL:units = "Pa" ;
        ...
	double TMP_min(range, azimuth, pressure) ;
		TMP_min:long_name = "Minimum Temperature" ;
		TMP_min:units = "K" ;
	double TMP_max(range, azimuth, pressure) ;
		TMP_max:long_name = "Maximum Temperature" ;
		TMP_max:units = "K" ;
	double TMP_mean(range, azimuth, pressure) ;
		TMP_mean:long_name = "Mean Temperature" ;
		TMP_mean:units = "K" ;
	double TMP_stdev(range, azimuth, pressure) ;
		TMP_stdev:long_name = "Standard Deviation Temperature" ;
		TMP_stdev:units = "K" ;
        ...
}
```
