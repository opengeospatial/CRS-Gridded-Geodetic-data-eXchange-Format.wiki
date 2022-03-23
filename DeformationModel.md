# Deformation model

An example of deformation model in YAML format is given in annex E.5 of GGXF draft 0.91.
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
netcdf DeformationModel {

    // global attributes:

    :conventions = "GGXF-1.0"
    :title = "Deformation model"
    :comment = "Defines the secular model (…snip…)"
    :institution = "Land Information New Zealand"
    :geospatial_lat_min =  -55.94
    :geospatial_lat_max =  -25.89
    :geospatial_lon_min =  160.62
    :geospatial_lon_max = -171.23
    :geospatial_bounds = "POLYGON ((-32.42 168.65, -34.98 168.10, …snip…))"

    // Other attributes (in particular CRS definitions) omitted for brevity.
    // A key information is that the "displacement" parameter contains values
    // along the direction of the source CRS axes. We need an unambiguous
    // mapping from "displacement" values to CRS axis. This mapping is:
    //
    //    * displacement(j, i, 0) are displacement along the first source CRS axis.
    //    * displacement(j, i, 1) are displacement along the second source CRS axis.

    group: nz_linz_nzgd2000-ndm-grid02 {
        dimensions:
            axis = 2

        group: ndm_grid_nuvel1a_eez {
            // group attributes:
                :comment = "Secular deformation model derived from NUVEL-1A rotation rates."
                // Omitted for brevity. 'affineCoeffs' would go here.

            dimensions:
                i = 73
                j = 67

            variables:
                float displacement(j, i, axis)
                    displacement:units = "metre"
                    // Other attributes ('unitSiRatio', etc.) omitted for brevity.

            // Nested and sibling groups omitted for brevity.
        }
    }
}
```
