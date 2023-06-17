![011 04_GEOLO_FullColor_RGB](https://user-images.githubusercontent.com/46536937/212421058-34e1e085-575f-4dc1-862f-415ecb48e7a8.png)

# Quick Start Instructions:
First, collect the files you will need to process all the data
|File                       |Category|Preferred Format|Function used to read|Description|
|---------------------------|--------|----------------|---------------------|-----------|
|Data*                      |Well Data|.csv or .txt    |pandas.read_csv())   |File Containing the well data. Needs to include for each well interval at least the following: unique well identifier, top depth/elevation, bottom depth/elevation, geologic description |
|Metadata*                  |Well Data|.csv or .txt    |pandas.read_csv())   |File containing well metadata. This should include unique well identifier (esp. if different file than Data), x-location of each well, y-location of each well    |
|XYZ*                       |Well Data|.csv or .txt    |pandas.read_csv())   |File containing well metadata. This should include unique well identifier (esp. if different file than Data or Metadata, x-location of each well, y-location of each well, and z-location of each well (intended for updated locations if not in main metadata table)           |
|Surface Elevation†         |Boundaries|.tif            |rioxarray.open_rasterio()|File containing surface elevation data, either as only band or first band|
|Bedrock Elevation†         |Boundaries|.tif            |rioxarray.open_rasterio()|File containing bedrock elevation data, either as only band or second band if it is the same file as Surface Elevation|
|Model Grid (or grid params)†|Boundaries|.tif            |rioxarray.open_rasterio()|File containing grid (empty or not) to which surface, bedrock, and output grids will be aligned), either as only band, or if the surface, bedrock, and model grid file are all the same, will default to bedrock grid (not yet implemented)|
|Lithology Definitions: Exact‡|Definitions|.csv or .txt    |pandas.read_csv())   |File containing definitions, with at minimum a column for input definition and one lithology definitions|
|Lithology Definitions: Starting‡|Definitions|.csv or .txt    |pandas.read_csv())   |File containing definitions, with at minimum a column for the starting substring of an input definition, and one for lithology definitions|
|Lithology Definitions: Wildcard‡|Definitions|.csv or .txt    |pandas.read_csv())   |File containing definitions, with at minimum a column for the wildcard substring of an input definition, and one for lithology definitions|
|Target Categories‡         |Definitions|.csv or .txt    |pandas.read_csv())   |File containing target categorizations, with at minimum a column containing the lithology definitions and one for the target categorization (usually, semi-boolean: target (1), not target (0), and (optional) unknown (-1)|
|**Optional Files:**       |                 |                |                     |           |
|Study area                |Boundaries|{geospatial file}|geopandas.read_file()|Geospatial polygon file able to be read by geopandas delineating the area of interest. If not specified, will use the bounding box of the input well dataset|

*, †, and ‡ indicate data that can be read in separately, or from the same file