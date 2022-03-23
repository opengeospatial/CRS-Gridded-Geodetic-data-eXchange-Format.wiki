# Velocity grid

An example of velocity grid in YAML format is given in annex E.4 of GGXF draft 0.91.
This page shows how it may look like in a netCDF file.
This example uses layout 2 of [Data Structure](./DataStructure) page.
For brevity, not all metadata are reproduced below because the intend is to focus on the way parameters are structured.
Only the metadata that can be mapped to the
[Attribute Convention for Data Discovery](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery_1-3)
are shown, as an opportunistic way to also show how we can map to some other existing conventions.
It does not means that GGXF standard should adopt those names,
only that the _mapping process_ to netCDF carrier may consider to rename a few attributes
for that specific carrier if better integration with existing netCDF readers is a goal.


```
netcdf VelocityGrid {

    // global attributes:

    :conventions = "GGXF-1.0"
    :title = "NZ hypothetical velocity grid"
    :comment = "The parent grid describes (…snip…)"
    :geospatial_lat_min =  -55.95
    :geospatial_lat_max =  -25.88
    :geospatial_lon_min =  160.6
    :geospatial_lon_max = -171.2

    // Other attributes (in particular CRS definitions) omitted for brevity.
    // A key information is that the "velocity" parameter contains values
    // along the direction of the source CRS axes. We need an unambiguous
    // mapping from "velocity" values to CRS axis. This mapping is:
    //
    //    * velocity(j, i, 0) are velocities along the first source CRS axis.
    //    * velocity(j, i, 1) are velocities along the second source CRS axis.

    group: national_velocity_model {
        // group attributes:
            // Omitted for brevity. 'affineCoeffs' would go here.

        dimensions:
            axis = 2
            i = 649
            j = 157

        variables:
            float velocity(j, i, axis)
                velocity:units = "m/yr"
                // Other attributes ('unitSiRatio', etc.) omitted for brevity.
    }
}
```
