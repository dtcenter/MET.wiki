<nowiki>
netcdf tc\_rmw\_dev\_test\_out {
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
<\nowiki>
