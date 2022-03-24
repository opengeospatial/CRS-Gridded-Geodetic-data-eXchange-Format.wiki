# NetCDF file structure examples

Examples in YAML format are given in annex E.2 to E.5 of GGXF draft 0.91.
This page shows how they may look like in a netCDF file.
Those examples use layout 2 of [Data Structure](./DataStructure) page.
No `parameter` attribute should be present in netCDF files using layout 2
(except maybe as informative metadata), because the netCDF variables are the parameters.
All attributes other than `parameter` should be present.

For brevity, not all metadata are reproduced below
because the intend is to focus on the way parameters are structured.
Only the metadata that can be mapped to the
[Attribute Convention for Data Discovery](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery_1-3)
are shown, as an opportunistic way to also show how we can map to some other existing conventions.
It does not means that GGXF standard should adopt those names,
only that the _mapping process_ to netCDF carrier may consider to rename a few attributes
for that specific carrier if better integration with existing netCDF readers is a goal.

The format used in this page is not YAML, but a format close to the output of a `ncdump -h` command.
It shows the structure and header content of a netCDF file.

## Geoid model
Derived from annex E.2 in GGXF draft 0.91.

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


## Geographic 2D offsets with accuracy
Derived from annex E.3 in GGXF draft 0.91.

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

### Remark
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


## Velocity grid
Derived from annex E.4 in GGXF draft 0.91.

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


## Deformation model
Derived from annex E.5 in GGXF draft 0.91.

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
