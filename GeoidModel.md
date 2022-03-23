# Geoid model example

An example of geoid model in YAML format is given in annex E.2 of GGXF draft 0.91.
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
netcdf GeoidModelExample {

// global attributes:
    :conventions = "GGXF-1.0"
    :title = "Geoid Model"
    :comment = "hybrid geoid"
    :geospatial_lat_min = -34.89
    :geospatial_lat_max = -22.13
    :geospatial_lon_min =  16.45
    :geospatial_lon_max =  32.96
    :institution = "National Geospatial Information"

    // Other attributes (in particular CRS definitions) omitted for brevity.
    // A key information is that the target CRS has only one dimension, so
    // the axis on which to assign values from the "geoidHeight" parameter
    // is unambiguous. Consequently an 'axis' dimension is not needed here.

    group: SA_geoid_2010 {
        // group attributes:
            // Omitted for brevity. 'affineCoeffs' would go here.

        dimensions:
            i = 409
            j = 313
            // In this example, there is no 'axis' dimension.

        variables:
            float geoidHeight(j, i)
                geoidHeight:long_name = "SA geoid 2010"
                geoidHeight:units = "metre"
                // Other attributes ('unitSiRatio', etc.) omitted for brevity.
    }
}
```
