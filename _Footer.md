![011 04_GEOLO_FullColor_RGB](https://user-images.githubusercontent.com/46536937/212421058-34e1e085-575f-4dc1-862f-415ecb48e7a8.png)

# Quick Start Instructions:
First, collect the files you will need to process all the data:
|File                       |Preferred Format|Function used to read|Description|
|---------------------------|----------------|---------------------|-----------|
|Data*                      |.csv or .txt    |pandas.read_csv())   |File Containing the well data. Needs to include for each well interval at least the following: unique well identifier, top depth/elevation, bottom depth/elevation, geologic description |
|Metadata*                  |.csv or .txt    |pandas.read_csv())   |           |
|XYZ*                       |.csv or .txt    |pandas.read_csv())   |           |
|Surface Elevation†         |.tif            |rioxarray.open_rasterio()|       |
|Bedrock Elevation†         |.tif            |rioxarray.open_rasterio()|       |
|Model Grid (or grid params)|.tif            |rioxarray.open_rasterio()|       |
|Lithology Definitions‡     |.csv or .txt    |pandas.read_csv())   |           |
|Target Definitions‡        |.csv or .txt    |pandas.read_csv())   |           |
|**Optional Files:**            |                |                     |           |
|Study area                |{geospatial file}|geopandas.read_file()|           |

*, †, and ‡ indicate data that can be read in separately, or from the same file