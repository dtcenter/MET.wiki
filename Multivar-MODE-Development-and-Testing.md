# MODE-Multivar Development

November 26

* MODE config file changes,
rewrite mode config to except arrays of dictionaries
`field = {}` to `field = [{}, {}]`

* New subdirs
`tools/core/mode/singlevar`
`tools/core/mode/multivar`

* Common .o files to either `vx_shapedata` or `tools/core/mode`

* Add internal test for boolean calculator

* Replace singlevar main with method to take StringArray arg
* Add StringArray intitializer to CommandLine class
