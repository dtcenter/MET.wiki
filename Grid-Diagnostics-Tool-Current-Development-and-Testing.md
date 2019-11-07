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
        },
        {
          name = "TMP";
          level = ["L0"];
          n_bins = 40;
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
	PRMSL_L0 = 100 ;
	TMP_L0 = 40 ;
variables:
	float PRMSL_L0(PRMSL_L0) ;
		PRMSL_L0:units = "Pa" ;
	float PRMSL_L0_min(PRMSL_L0) ;
		PRMSL_L0_min:units = "Pa" ;
	float PRMSL_L0_max(PRMSL_L0) ;
		PRMSL_L0_max:units = "Pa" ;
	float TMP_L0(TMP_L0) ;
		TMP_L0:units = "K" ;
	float TMP_L0_min(TMP_L0) ;
		TMP_L0_min:units = "K" ;
	float TMP_L0_max(TMP_L0) ;
		TMP_L0_max:units = "K" ;
	uint hist_PRMSL_L0_SAO(PRMSL_L0) ;
		hist_PRMSL_L0_SAO:name = "hist_PRMSL_L0_SAO" ;
		hist_PRMSL_L0_SAO:long_name = "histogram of PRMSL at L0 over SAO" ;
		hist_PRMSL_L0_SAO:level = "L0" ;
		hist_PRMSL_L0_SAO:desc = "NA" ;
		hist_PRMSL_L0_SAO:masking_region = "SAO" ;
		hist_PRMSL_L0_SAO:smoothing_method = "NEAREST" ;
		hist_PRMSL_L0_SAO:smoothing_neighborhood = 1 ;
	uint hist_PRMSL_L0_NAO(PRMSL_L0) ;
		hist_PRMSL_L0_NAO:name = "hist_PRMSL_L0_NAO" ;
		hist_PRMSL_L0_NAO:long_name = "histogram of PRMSL at L0 over NAO" ;
		hist_PRMSL_L0_NAO:level = "L0" ;
		hist_PRMSL_L0_NAO:desc = "NA" ;
		hist_PRMSL_L0_NAO:masking_region = "NAO" ;
		hist_PRMSL_L0_NAO:smoothing_method = "NEAREST" ;
		hist PRMSL_L0_NAO:smoothing_neighborhood = 1 ;
	uint hist_TMP_L0_SAO(TMP_L0) ;
		hist_TMP_L0_SAO:name = "hist_TMP_L0_SAO" ;
		hist_TMP_L0_SAO:long_name = "histogram of TMP at L0 over SAO" ;
		hist_TMP_L0_SAO:level = "L0" ;
		hist_TMP_L0_SAO:desc = "NA" ;
		hist_TMP_L0_SAO:masking_region = "SAO" ;
		hist_TMP_L0_SAO:smoothing_method = "NEAREST" ;
		hist_TMP_L0_SAO:smoothing_neighborhood = 1 ;
	uint hist_TMP_L0_NAO(TMP_L0) ;
		hist_TMP_L0_NAO:name = "hist_TMP_L0_NAO" ;
		hist_TMP_L0_NAO:long_name = "histogram of TMP at L0 over NAO" ;
		hist_TMP_L0_NAO:level = "L0" ;
		hist_TMP_L0_NAO:desc = "NA" ;
		hist_TMP_L0_NAO:masking_region = "NAO" ;
		hist_TMP_L0_NAO:smoothing_method = "NEAREST" ;
		hist_TMP_L0_NAO:smoothing_neighborhood = 1 ;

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

## Bin interval output?

```
data:

 TMP_L0 = 270.5, 271.5, ..., 309.5 ;  

 TMP_L0_min = 270, 271, ..., 309 ;  

 TMP_L0_max = 271, 272, ..., 310 ;  
```

# Proposed Grid-Diagnostics Config Options

## Joint histograms specification?

```
    field = [
        {
          name = "PRMSL";
          level = ["L0"];
          n_bins = 100;
          range = [95000, 105000]; // Pa
        },
        {
          name = "TMP";
          level = ["P1000", "P800", "P500"];
          n_bins = 70;
          range = [240, 310]; // K
        }
    ]
    joint = ["#1 #4"]; // PRMSL/L0 with TMP/P500
```

```
dimensions:
	PRMSL_L0 = 100 ;
	TMP_P1000 = 70 ;
	TMP_P800 = 70 ;
	TMP_P500 = 70 ;
variables:
	...
	uint hist_PRMSL_L0_TMP_P500_NAO(PRMSL_L0, TMP_P500) ;
	...
```

## Open-ended range specification required?

```
    range = [<250, 310]; // K
```

## Wrapper

* normalize histograms to probability distribution functions
*  _p(A)_, _p(A, B)_
* _\<A\>(B) =_ sum _<sub>A</sub> A p(A, B) dA_
* _\<B\>(A) =_ sum _<sub>B</sub> B p(A, B) dB_
* standard deviations, correlation, higher moments
* plotting
