# Data structure pros & cons

[Issue #28](https://github.com/opengeospatial/CRS-Gridded-Geodetic-data-eXchange-Format/issues/28)
discusses two approaches for storing parameters in a netCDF file.
This wiki page lists the pros & cons.
Please feel free to edit for adding counter-arguments, _etc._
Note that this page intentionally omits arguments about performance
because we have not done any benchmark for supporting a layout or the other.

## Layout 1: all parameters in a single variable

Example (simplified):

```
group: Canada {
  dimensions:
    parameter = 4 ;

  // group attributes:
    :parameters.0.parameterName = "latitudeOffset" ;
    :parameters.0.angleUnit = "arc-second" ;
    :parameters.1.parameterName = "longitudeOffset" ;
    :parameters.1.angleUnit = "arc-second" ;
    :parameters.2.parameterName = "latitudeOffsetUncertainty" ;
    :parameters.2.lengthUnit = "metre" ;
    :parameters.3.parameterName = "longitudeOffsetUncertainty" ;
    :parameters.3.lengthUnit = "metre" ;

  group: East {
    dimensions:
      i = 529 ;
      j = 241 ;
    variables:
      float data(j, i, parameter) ;

  group: West {
    dimensions:
      i = 500 ;
      j = 250 ;
    variables:
      float data(j, i, parameter) ;
```

### Pros

* Reading the first lines of the header tell us what the whole file contains.
* Enforce the same structure in all sub-groups (`East` and `West` in above example).
* Units of measurement (or other attributes) declared only once, in the header.

### Cons

* Introduce an indirection level:
  * Parameter name, unit, _etc._ are not directly on the variable declaration.
  * The content of `data` can be understood only by parsing global attributes using a naming convention.
  * Naming convention is more fragile than attributes associated directly to the variable.
* This is an uncommon way to store data in a netCDF file:
  * Software that are not GGXF-aware may have more difficulties to display those data.
  * Human readers not familiar with GGXF may need more effort for understanding the data.
  * Developers may need to do more work for resolving the indirection level in reading `data`.
* Mapping from parameters to CRS axes is ambiguous.
  How do we know that `latitudeOffset` contains the values for the first CRS axis?
  * We could match parameter name with CRS axis name, but this is fragile.
  * We could assume that parameters are listed in the same order than CRS axes,
    but how do we know that `latitudeOffsetUncertainty` is the beginning
    of a new set of parameters to associate to CRS axes and not a standalone parameter?



## Layout 2: a variable for each parameters with all CRS axes together

**Goal:** establish a formal relationship between parameters such as "latitude offset" and CRS axes.
A straightforward and unambiguous mechanism could be to assign a netCDF dimension to axis index.
Every parameters for which there is one value per CRS axis should have an axis dimension.
In a two-dimensional grid, we would have a 3-dimensional netCDF variable such as `float offset(j, i, axis)`.
In a three-dimensional grid, we would have a 4-dimensional netCDF variable such as `float offset(k, j, i, axis)`, _etc._
(note that grid dimension is independent of CRS dimension).
The axis dimension is always last in the list of netCDF dimensions.

Example (simplified):

```
group: Canada {
  dimensions:
    axis = 2 ;

  group: East {
    dimensions:
      i = 529 ;
      j = 241 ;
    variables:
      float offset(j, i, axis) ;
          offset:unit = "arc-second" ;
      float uncertainty(j, i, axis) ;
          uncertainty:unit = "metre" ;

  group: West {
    dimensions:
      i = 500 ;
      j = 250 ;
    variables:
      float offset(j, i, axis) ;
          offset:unit = "arc-second" ;
      float uncertainty(j, i, axis) ;
          uncertainty:unit = "metre" ;
```

### Pros

* Closer to the common pattern in netCDF files:
  * Software/human would probably display/understand those data with less effort.
  * Would allow us to also leverage existing practices for data packing, _etc._
* No need for the indirection level introduced by the `parameters` attributes.
  * Important information is attached directly on the variable
    (instead of global attribute fetched by naming convention).
* Unambiguous relationship between parameter values and CRS axes.


### Cons

* Nothing force data producers to use a consistent set of variables in all sub-groups.
* Units of measurement (or other attributes) is repeated in each variable
  and could be inconsistent between two sub-groups.
* Can not determine easily the content of the whole file;
  we have to inspect and combine the content of each sub-group.
  * Counter-argument: could be addressed by discovery metadata.


### Discovery metadata

This is a little bit orthogonal with the data structure discussion.
But to illustrate how the last "con" could be mitigated,
below is what may look like ISO 19115-like discovery metadata
(actual metadata can be much richer than this example):

```
// global attributes
:metadata.identificationInfo.citation.title = "National Transformation v2.0" ;
:metadata.identificationInfo.extent.description = "Canada" ;
:metadata.identificationInfo.extent.geographicElement.westBoundLongitude = … ;
:metadata.identificationInfo.extent.geographicElement.eastBoundLongitude = … ;
:metadata.identificationInfo.extent.geographicElement.southBoundLatitude = … ;
:metadata.identificationInfo.extent.geographicElement.northBoundLatitude = … ;
:metadata.contentInfo.extent.attributeGroup.attribute[0].description = "Offset" ;
:metadata.contentInfo.extent.attributeGroup.attribute[0].units = "arc-second" ;
:metadata.contentInfo.extent.attributeGroup.attribute[1].description = "Offset uncertainty" ;
:metadata.contentInfo.extent.attributeGroup.attribute[1].units = "metre" ;
```

Those metadata are only for informative purposes (discovery) and are not expected to be used for processing.
The authoritative values for processing purposes are the attributes associated to variables.

**Note** [Issue #30](https://github.com/opengeospatial/CRS-Gridded-Geodetic-data-eXchange-Format/issues/30) also discusses the use of parameter metadata in the file header, in this case to ensure consistency in the definition of metadata across grids.  The file header metadata describes the the characteristics of a parameter whenever it is used in the GGXF file.  This includes units, description (if it needs it), uncertainty measure etc.

The parameter definition in a group defines which parameters are actually defined in that group.  This could include allocation to variables as described above.  It would not include units, etc as these must be consistent through the file (I believe).  In issue #30 the group metadata is in a groupParameters attribute, as opposed to the parameters attribute in the file header.  

To simplify the commonest use case (GGXF has just one group) the groupParameters attribute could be optional - the default would be all parameters as defined in the file header.

## Layout 3: authoritative grid metadata in GGXF header

**Goal:** enforce consistent units/stochastic definition of parameters throughout GGXF.  Support the option of partitioning parameters in several grids (netCDF variables), in particular option of separating uncertainty from value.  Allow programs to efficiently determine GGXF contents without reading groups/grids.

** Note ** for NetCDF GGXF files the  parameter units etc _could_ be replicated in netCDF variable attributes is in layout 2 to better match netCDF convention.  This should be either mandatory or not permitted.  Having optional values would create potential for programmes written by NetCDF familiar engineers which didn't use the header parameter definitions and which would fail when the encountered GGXF file with only header parameter definitions.

(With apologies this example is YAML format - but I think it still carries the intent).

``` yaml
ggxfVersion: "1.0"
filename: "27to83.gxt"
content: geographic2dOffsets
version: "National Transformation v2_0"
parameters:
  - parameterName: latitudeOffset
    angleUnit: arc-second
    unitSiRatio: 4.84813681109536E-06
  - parameterName: longitudeOffset
    angleUnit: arc-second
    unitSiRatio: 4.84813681109536E-06
  - parameterName: latitudeOffsetUncertainty
    lengthUnit: metre
    unitSiRatio: 1.0
    uncertaintyMeasure: 2CEP
    defaultValue: 0.05
  - parameterName: longitudeOffsetUncertainty
    lengthUnit: metre
    unitSiRatio: 1.0
    uncertaintyMeasure: 2CEP
    defaultValue: 0.05

groups:
  - groupName: "National Transformation v2_0"
    groupParameters:
        offset: [latitudeOffset,longitudeOffset]
        uncertainty: [latitudeOffsetUncertainty, longitudeOffsetUncertainty]
    grids:
      - gridName: CAeast
        affineCoeffs: [60.0, 0.0, -0.08333333333333333, -88.0, 0.08333333333333333, 0.0]
        nGridi: 529
        nGridj: 241
        offset: [ ... ]
        uncertainty: [ .... ]
        # Note: in netcdf a dimension must be defined for the number of parameters in offset and uncertainty.
        # I suggest these are called noffset, nuncertainty.  These are an implementation detail of NetCDF and 
        # are redundant in the YAML format for which the parameters array length is sufficient

```

## Impact on GGXF specification

With both layout 2 and layout 3 there is a question for GGXF as to how much to specify.  Currently the specification defines the list of valid names for parameters that each GGXF type may use.

Should it specify how these are used for each type.  For example should it specify that a "geographic2dOffsets" must have variables called offset and uncertainty  which must have variable as in the example.  

Alternatively it could simply specify that there is a groupParameter which defines the variable names used for the grid data, with the only constraint being that it should not conflict with any of the specified attributes of a grid header (eg affineCoeffs). In this case the variable names would be at the discretion of the producer who could use any variable names and distribute the parameters amongst them as they wanted.  This would put an overhead on software to manage the mapping from grid variable names and dimensions to the values it needs for coordinate transformations.  With this approach any of the following would be valid for geographic2dOffsets:

```yaml
    groupParameters:
        offset: [longitudeOffset,latitudeOffset]
        uncertainty: [longitudeOffsetUncertainty, latitudeOffsetUncertainty]

   groupParameters: 
        data: [latitudeOffset,longitudeOffset,latitudeOffsetUncertainty, longitudeOffsetUncertainty]

   groupParameters:
        latdata: [ latitudeOffset, latitudeOffsetUncerainty ]
        londata: [ longitudeOffset, longitudeOffsetUncertainty ]

   groupParameters:
        latitudeOffset: [ latitudeOffset ]
        longitudeOffset: [ longitudeOffset ]
        latitudeOffsetUncertainty: [ latitudeOffsetUncertainty ]
        longitudeOffsetUncertainty: [ longitudeOffsetUncertainty ]

   # or .. to be perverse ..
   groupParameters:
        uncleCharlie : [ latitudeOffset, latitudeOffsetUncerainty ]
        marthaJane : [ longitudeOffset, longitudeOffsetUncertainty ]

```

