# Sample Grid-Diagnostics Config Options

```
//
// Model
//
model = "GFS-FV3";

//
// Data fields
//
data = {
    field = [
        {
          name = "PRMSL";
          level = ["L0"];
          n_bins = 100;
          range = [95000, 105000]; // Pa
          joint = ["#2"];
        },
        {
          name = "TMP";
          level = ["P1000", "P800", "P500"];
          n_bins = 100;
          range = [270, 310]; // K
        }
    ];
}

mask = {
    grid = [  ];  
    poly = [ "MET_BASE/poly/SAO.poly", "MET_BASE/poly/NAO.poly" ];
```

# Sample Grid-Diagnostics Output
```
netcdf grid_diag_histogram {
dimensions:
	bin = 100 ;
variables:
	float PRMSL_L0_SAO(bin) ;
		PRMSL_L0_SAO:name = "PRMSL" ;
		PRMSL_L0_SAO:long_name = "PRMSL at L0" ;
		PRMSL_L0_SAO:level = "L0" ;
		PRMSL_L0_SAO:units = "Pa" ;
		PRMSL_L0_SAO:init_time = "20160929_000000" ;
		PRMSL_L0_SAO:init_time_ut = "1475107200" ;
		PRMSL_L0_SAO:valid_time = "20161004_210000" ;
		PRMSL_L0_SAO:valid_time_ut = "1475614800" ;
		PRMSL_L0_SAO:_FillValue = -9999.f ;
		PRMSL_L0_SAO:desc = "NA" ;
		PRMSL_L0_SAO:masking_region = "SAO" ;
		PRMSL_L0_SAO:smoothing_method = "NEAREST" ;
		PRMSL_L0_SAO:smoothing_neighborhood = 1 ;
	float PRMSL_L0_NAO(bin) ;
		PRMSL_L0_NAO:name = "PRMSL" ;
		PRMSL_L0_NAO:long_name = "PRMSL at L0" ;
		PRMSL_L0_NAO:level = "L0" ;
		PRMSL_L0_NAO:units = "Pa" ;
		PRMSL_L0_NAO:init_time = "20160929_000000" ;
		PRMSL_L0_NAO:init_time_ut = "1475107200" ;
		PRMSL_L0_NAO:valid_time = "20161004_210000" ;
		PRMSL_L0_NAO:valid_time_ut = "1475614800" ;
		PRMSL_L0_NAO:_FillValue = -9999.f ;
		PRMSL_L0_NAO:desc = "NA" ;
		PRMSL_L0_NAO:masking_region = "NAO" ;
		PRMSL_L0_NAO:smoothing_method = "NEAREST" ;
		PRMSL_L0_NAO:smoothing_neighborhood = 1 ;
	float TMP_L0_SAO(bin) ;
		TMP_L0_SAO:name = "TMP" ;
		TMP_L0_SAO:long_name = "TMP at L0" ;
		TMP_L0_SAO:level = "L0" ;
		TMP_L0_SAO:units = "K" ;
		TMP_L0_SAO:init_time = "20160929_000000" ;
		TMP_L0_SAO:init_time_ut = "1475107200" ;
		TMP_L0_SAO:valid_time = "20161004_210000" ;
		TMP_L0_SAO:valid_time_ut = "1475614800" ;
		TMP_L0_SAO:_FillValue = -9999.f ;
		TMP_L0_SAO:desc = "NA" ;
		TMP_L0_SAO:masking_region = "SAO" ;
		TMP_L0_SAO:smoothing_method = "NEAREST" ;
		TMP_L0_SAO:smoothing_neighborhood = 1 ;
	float TMP_L0_NAO(bin) ;
		TMP_L0_NAO:name = "TMP" ;
		TMP_L0_NAO:long_name = "TMP at L0" ;
		TMP_L0_NAO:level = "L0" ;
		TMP_L0_NAO:units = "K" ;
		TMP_L0_NAO:init_time = "20160929_000000" ;
		TMP_L0_NAO:init_time_ut = "1475107200" ;
		TMP_L0_NAO:valid_time = "20161004_210000" ;
		TMP_L0_NAO:valid_time_ut = "1475614800" ;
		TMP_L0_NAO:_FillValue = -9999.f ;
		TMP_L0_NAO:desc = "NA" ;
		TMP_L0_NAO:masking_region = "NAO" ;
		TMP_L0_NAO:smoothing_method = "NEAREST" ;
		TMP_L0_NAO:smoothing_neighborhood = 1 ;
	float PRMSL(bin) ;
		PRMSL:units = "Pa" ;
	float TMP(bin) ;
		TMP:units = "K" ;

// global attributes:
		:MET_version = "V8.1" ;
		:MET_tool = "grid_diag" ;
		:model = "GFS-FV3" ;
		:Projection = "LatLon" ;
		:lat_ll = "-90.000000 degrees_north" ;
		:lon_ll = "0.000000 degrees_east" ;
		:delta_lat = "0.250000 degrees" ;
		:delta_lon = "0.250000 degrees" ;
		:Nlat = "721 grid_points" ;
		:Nlon = "1440 grid_points" ;
}
```

# Proposed Grid-Diagnostics Config Options
