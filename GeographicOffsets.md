# Geographic 2D offsets with accuracy

An example of geographic offsets in YAML format is given in annex E.3 of GGXF draft 0.91.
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
netcdf GeographicOffsetsExample {

    // global attributes:

    :conventions = "GGXF-1.0"
    :title = "Geographic 2D offsets with accuracy"
    :geospatial_lat_min =  -40.0
    :geospatial_lat_max =   60.0
    :geospatial_lon_min = -141.0
    :geospatial_lon_max =  -88.0
    :institution = "Geodetic Survey Division, Natural Resources Canada"

    // Other attributes (in particular CRS definitions) omitted for brevity.
    // A key information is that the "offset" parameter contains values to
    // add to coordinates in the source CRS, which is two-dimensional.
    // We need an unambiguous mapping from "offset" values to CRS axis.
    // This mapping is:
    //
    //    * offset(j, i, 0) are offsets to apply on the first source CRS axis.
    //    * offset(j, i, 1) are offsets to apply on the second source CRS axis.

    group: National_Transformation_v2_0 {
        dimensions:
            axis = 2

        group: CAwest {
            // group attributes:
                // Omitted for brevity. 'affineCoeffs' would go here.

            dimensions:
                i = 649
                j = 157

            variables:
                float offset(j, i, axis)
                    offset:units = "arc-second"
                    // Other attributes ('unitSiRatio', etc.) omitted for brevity.
                float offsetUncertainty(j, i, axis)
                    offset:units = "metre"
                    // Other attributes ('unitSiRatio', etc.) omitted for brevity.
        }

        group: CAeast {
            // group attributes:
                // Omitted for brevity. 'affineCoeffs' would go here.

            dimensions:
                i = 529
                j = 241

            variables:
                float offset(j, i, axis)
                    offset:units = "arc-second"
                    // Other attributes ('unitSiRatio', etc.) omitted for brevity.
                float offsetUncertainty(j, i, axis)
                    offset:units = "metre"
                    // Other attributes ('unitSiRatio', etc.) omitted for brevity.

            // Nested groups omitted for brevity.
        }
    }
}
```


## Remark

GGXF specification currently said:

> note that the GGXF format requires longitudes to be positive eastwards
> but in the NTv2 format longitudes are positive westwards.
> Therefore the signs of the longitude offsets in a GGXF file are reversed from those found in an NTv2 file.

I think it would be easier for implementors if the offset values were always _added_ to the coordinate values in source CRS,
with the `axis` dimension in the same order as the axes in the CRS and regardless axis directions.
The consequence is that instead of:

> GGXF format requires longitudes to be positive eastwards

We would have something like below (may need rewording):

> GGXF format requires longitude offsets to be positive in the same direction than the CRS axis on which the offset is added.
  The same rule applied to latitude offsets as well.

In above example where axis directions are (NORTH, EAST), it makes no difference.
But if axis directions were (NORTH, WEST), it would make a difference and having
offsets always positive toward East would actually require more work from developer side.
