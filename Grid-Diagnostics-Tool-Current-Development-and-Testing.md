# Proposed Grid-Diagnostics Config Options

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
