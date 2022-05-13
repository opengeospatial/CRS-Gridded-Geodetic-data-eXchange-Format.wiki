# NetCDF layout proposal

The proposal described in this page follows the following principles:

* The affine transform matrix (including the last [0 0 … 1] row) shall be square.
* Let dim(_G_) (for "grid domain dimension") the number of dimensions of the interpolation CRS.
  The number of rows and columns in the affine transform matrix shall be dim(_G_) + 1 (for the translation column).
* NetCDF variables shall have at least dim(_G_) netCDF dimensions. But they may have more:
  * NetCDF variables with exactly dim(_G_)     netCDF dimensions provide **scalar** values at each grid node.
  * NetCDF variables with exactly dim(_G_) + 1 netCDF dimensions provide **vector** values at each grid node.
  * NetCDF variables with exactly dim(_G_) + 2 netCDF dimensions provide **matrix** values at each grid node (if useful).
  * It is theoretically possible to continue with +3, +4, _etc._ for tensors.
* Using a netCDF variables is a two steps process:
  * The first dim(_G_) netCDF dimensions are used for locating the grid cell.
  * The remaining netCDF dimensions (if any) identify a value in the vector (or matrix, tensor, …).

For example if the interpolation CRS has 2 geodetic dimensions,
then netCDF variables shall have at least 2 netCDF dimensions.
In this page those dimensions are named:

* _i_ for the column index in the grid.
* _j_ for the row index in the grid.

For vector data, an additional netCDF dimension needs to be added.
This page uses _axis_ as the netCDF dimension name.
However the GGXF specification does not need to enforce any particular naming convention for those dimensions.
What matter is their order, not their name. In a netCDF file, dimensions are listed in what looks like a reverse order
(technically, dimensions are listed from slowest varying index to fastest varying index in a row-major array layout).
For example `parameter(k, j, i)` where _k_ is the grid plane (in 3D case), _j_ is the grid row and _i_ is the grid column.

Parameters can be classified as scalar data or vector data as desired.
The classification is defined by the operation method.
For example:

* A _Geoid model_ operation method may declare that data are scalar values to be subtracted from the heights.
* A _Geographic offset_ operation method may declare that data are vectors to be added to source coordinates.

The classification as scalar or vector should follow _mathematical meaning_ instead of storage tricks.
If an operation method is conceptually adding a displacement vector to a position, then those data should be stored as vectors.
Uncertainties can also be view as vectors, because they can be interpreted as the absolute values of maximal offset vectors.
Vectors are defined in some mathematical space, and in this proposal the mathematical space is defined by the CRS.

The above paragraph does not mean that we support only Euclidean algebra,
such as adding an offset vector to a position by adding each term with the simple `+` operator.
The formulas to use for computing geometric properties depend on the CRS or on the operation method.
This is consistent with current situation with ISO 19111 model:
in a projected CRS we can use (in a small domain of validity)
the Pythagorian formula for computing a distance between points,
but in a geographic CRS we need to use different formulas.
The same applies to GGXF: the way to add an offset vector to a position depends on the CRS and on the operation method.

This proposal extends the concept of _coordinate tuple_ defined in ISO 19111:

> **tuple:** ordered list of values.
>
> **coordinate tuple:** tuple composed of coordinates.
> The number of coordinates in the coordinate tuple equals the dimension of the coordinate system;
> the order of coordinates in the coordinate tuple is identical to the order of the axes of the coordinate system.

The vectors in this proposal could be described as below (for example):

**offset tuple:** tuple composed of differences in coordinate values.
The number of values in the offset tuple equals the number of coordinates in the coordinate tuples;
the order of values in the offset tuple is identical to the order of the coordinates in the coordinate tuples.




# Axis variable

In netCDF files, the _variable_ names are independent of the _dimension_ names.
But according CF-convention, sometime variables intentionally have the same name than their dimension.
Example:

```
dimensions:
    latitude  = 180
    longitude = 360

variables:
    float latitude(latitude)
    float longitude(longitude)
    float height(latitude, longitude)
```

By CF-convention, variables named as their dimension (`latitude` and `longitude` in above exemple)
give the mapping from grid indices to some external space (geodetic coordinates in above example).
For example the elevation value given by `height[10, 20]`
is located at the geodetic coordinates (`latitude[10]`, `longitude[20]`).

In GGXF file we use affine transforms instead of CF-convention.
Affine transforms are flexible (they can express axes swapping, reversal of axis directions, _etc._),
can be concatenated efficiently (with matrix multplications) in a chain of ISO 19111 Coordinate Operations,
and can be inverted efficiently (by contrast, CF-convention requires relatively costly searches in the array).
However the CF-convention is still useful for mapping _grid_ indices to _CRS axis_ indices.
I propose that GGXF files have an `axis` variable of the same name than the `axis` dimension.
This variable contains the indices of the CRS axes to use. Advantages are:

* Allow to use a subset of CRS axes.
* Allow producers to use a canonical axis ordering (e.g. longitude, latitude) if they really want.

Example: suppose a transformation from some legacy datum to WGS 84.
Suppose that the target CRS is ESPG:4326 with (latitude, longitude)
axis order as mandated by EPSG definition.
Suppose that the producer wants to store offset values in (longitude, latitude) axis order.
The header could be as below:


```
dimensions:
    i = 100
    j = 200
    axis = 2

variables:
    axis(axis)
        axis:crs = "targetCRS"
    offset(j, i, axis)

axis = 1, 0
```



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
            axis = 1

        variables:
            axis(axis)
                axis::crs = "targetCRS"
                // Contains only one value, which is 0.

            float geoidHeight(j, i, axis)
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

        variables:
            axis(axis)
                axis::crs = "targetCRS"
                // Values would be {1,0} is (longitude, latitude) axis order is desired.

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
            axis(axis)
                axis::crs = "targetCRS"
            float velocity(j, i, axis)
                velocity:units = "m/yr"
                // Other attributes ('unitSiRatio', etc.) omitted for brevity.
    }
}
```


## Deformation model
Derived from annex E.5 in GGXF draft 0.91.
Contrarily to above examples, this example contains also the GGXF-specific attributes
(i.e. attributes defined outside CF and ACDD conventions) in order to provide a more complete example.
GGXF-specific attributes have the same name than the corresponding attributes in the YAML file.
GGXF attributes that can be mapped to CF or ACDD convention have been renamed according the latter.
The main changes are:

| Old name             | New name              | Comment                                                                           |
| -------------------- | --------------------- | --------------------------------------------------------------------------------- |
| `ggxfVersion`        |                       | Omitted because the version is included in the `conventions` attribute.           |
| `filename`           | `source_file`         | Assuming that it is the name of the YAML file used for producing the netCDF file. |
| `version`            | `product_version`     | ACDD convention.                                                                  |
| `remark`             | `title` and `summary` | Single line in `title` and remaining in `summary` attribute (ACDD convention).    |
| `partyName`          | `institution`         | ACDD convention.                                                                  |
| `publicationDate`    | `date_issued`         | Date format is ISO 8601:2004.                                                     |
| `licence`            | `license`             | ACDD convention uses that spelling.                                               |
| `southBoundLatitude` | `geospatial_lat_min`  | ACDD convention.                                                                  |
| `westBoundLongitude` | `geospatial_lon_min`  | ACDD convention.                                                                  |
| `northBoundLatitude` | `geospatial_lat_max`  | ACDD convention.                                                                  |
| `eastBoundLongitude` | `geospatial_lon_max`  | ACDD convention.                                                                  |
| `boundingPolygon`    | `geospatial_bounds`   | ACDD convention, format is WKT, CRS is EPSG:4326 (latitude/longitude axis order). |

The comment on the right side said from which convention the attribute name come from.

References:

* [ACDD conventions](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery_1-3#Global_Attributes)

```
netcdf DeformationModel {

    // global attributes:

    :conventions           = "GGXF-1.0"                             // CF/ACDD
    :source_file           = "nzgd2000-20180701-subset.yaml"        // was "filename" in GGXF
    :content               = "deformationModel"                     // GGXF
    :product_version       = "20180701"                             // ACDD (was "version" in GGXF)
    :title                 = "New Zealand Deformation Model"        // CF/ACDD (was "remark" in GGXF)
    :summary               = "Defines the secular model (…snip…)"   // ACDD (was "remark" in GGXF)
    :institution           = "Land Information New Zealand"         // ACDD (was "partyName" in GGXF)
    :deliveryPoint         = "Level 7, Radio New Zealand House (…)" // GGXF
    :addressCity           = "Wellington"                           // GGXF
    :postalCode            = "6145"                                 // GGXF
    :electronicMailAddress = "customersupport@linz.govt.nz"         // GGXF
    :onlineResourceLinkage = "http://www.linz.govt.nz/nzgd2000"     // GGXF
    :date_issued           = "2018-07-01"                           // ACDD (was "publicationDate" in GGXF)
    :license = "Creative Commons Attribution 4.0 International"     // Renamed from "licence".
    :geospatial_lat_min  =  -55.94                                  // ACDD (was "southBoundLatitude" in GGXF)
    :geospatial_lat_max  =  -25.89                                  // ACDD (was "northBoundLatitude" in GGXF)
    :geospatial_lon_min  =  160.62                                  // ACDD (was "westBoundLongitude" in GGXF)
    :geospatial_lon_max  = -171.23                                  // ACDD (was "eastBoundLongitude" in GGXF)
    :geospatial_bounds   = "POLYGON ((-32.42 168.65, -34.98 168…))" // ACDD (was "boundingPolygon" in GGXF)
    :interpolationCrsWkt = "GEOGCRS[\"NZGD2000\", …]"               // GGXF
    :sourceCrsWkt        = "GEOGCRS[\"NZGD2000\", …]"               // GGXF
    :targetCrsWkt        = "GEOGCRS[\"ITRF96\", …]"                 // GGXF
    :operationAccuracy   = 0.01                                     // GGXF
    :uncertaintyMeasure_horizontal = "2CEP"                         // GGXF
    :uncertaintyMeasure_vertical   = "2SE"                          // GGXF
    :deformationApplicationMethod  = "addition"                     // GGXF
    :interpolationMethod           = "bilinear"                     // GGXF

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
                axis(axis)
                    axis::crs = "targetCRS"
                float displacement(j, i, axis)
                    displacement:units = "metre"
                    // Other attributes ('unitSiRatio', etc.) omitted for brevity.

            // Nested and sibling groups omitted for brevity.
        }
    }
}
```
