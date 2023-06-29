For each of the input files, the following formatting should be taken into consideration:

# Well Data
**Well Intervals with Descriptions: well_data**
A file or files that can be read by pandas.read_csv() should have the following data and columns:
- Unique well ID: Unique identifying name or number for each well (e.g., [API Number](https://en.wikipedia.org/wiki/API_well_number))
- Top: the depth (or elevation) at the top of the well interval in each row
- Bottom: the depth (or elevation) at the bottom of the well interval in each row
- Description: a geologic description of the well interval in each row

**Individual well information and their location data: metadata**
This file (or another metadata file) should have the following data and columns:
- Unique well ID (if another file, it will need to be joined with the other table using this ID)
- X location: the x-coordinate for each well (often Longitude)
- Y location: the y-coordinate for each well (often Latitude)
- Z location: the z-coordinate for each well (i.e., the surface elevation)
- Coordinate Reference System: The coordinate reference system of the coordinates above (does not need to be a separate column if all coordinates are in the same CRS)

## Examples: 
Examples of different file/column/field organization are shown below. The first line of each table is the field names, and the following lines have example data.

***

### Separate data file and metadata file
Data (i.e., the descriptions for each well interval) and metadata (the well location) are contained in separate files
**Well Data File**
| API_NUMBER | FORMATION                              | TOP | BOTTOM | ... |
|------------|----------------------------------------|-----|--------|-----|
|120010001400|dolomite, sandy, silty, light gray, fine| 0   | 25     | ... |
|120010001400|limestone, cherty, fine/coarse, medium gray|25| 71     | ... |
|120010001500|clay, sandy, & silty                    | 0   | 60     | ... |
|120010001500|shale                                   | 60  | 80     | ... |
| ...        |  ...                                   | ... | ...    | ... |

**Description of each column in well data file:**
* API_NUMBER: unique well identifier
* FORMATION: description of the geology at each interval
* TOP: Depth at top of well interval
* BOTTOM: Depth at bottom of well interval
* ...: other potential columns (as desired, not needed)

**Well Metadata File**
| API_NUMBER | LATITUDE | LONGITUDE | ELEVATION_FT | ... |
|------------|----------|-----------|--------------|-----|
|120010000400|40.051772 |-90.995909 | 731          | ... |
|120010001400|40.021306 |-91.086866 | 760          | ... |
|120010001500|40.109237 |-91.40366  | 493          | ... |
| ...        |  ...     |...        | ...          | ... |

**Description of each column in well metadata file:**
* API_NUMBER: unique well identifier
* LATITUDE: y coordinate of well (all rows are known to be EPSG:4269)
* LONGITUDE: X coordinate of well (all rows are known to be EPSG:4269)
* ELEVATION_FT: Z coordinate of well (feet above sea level)
* ...: other potential columns (as desired, not needed)

***

### Single data file for both well data and metadata
**Well Data File**
| API_NUMBER | LATITUDE | LONGITUDE | SURF_ELEV_FT | FORMATION                              | TOP | BOTTOM | ... |
|------------|----------|-----------|--------------|----------------------------------------|-----|--------|-----|
|120010001400|40.051772 |-90.995909 | 731          |dolomite, sandy, silty, light gray, fine| 0   | 25     | ... |
|120010001400|40.051772 |-90.995909 | 731          |limestone, cherty, fine/coarse, medium gray|25| 71     | ... |
|120010001500|40.109237 |-91.40366  | 493          |clay, sandy, & silty                    | 0   | 60     | ... |
|120010001500|40.109237 |-91.40366  | 493          |shale                                   | 60  | 80     | ... |
| ...        |  ...     |...        | ...          |  ...                                   | ... | ...    | ... |

**Description of each column in well data file:**
* API_NUMBER: unique well identifier
* LATITUDE: y coordinate of well (all rows are known to be EPSG:4269)
* LONGITUDE: X coordinate of well (all rows are known to be EPSG:4269)
* SURF_ELEV_FT : Z coordinate of well (feet above sea level)
* FORMATION: description of the geology at each interval
* TOP: Depth at top of well interval
* BOTTOM: Depth at bottom of well interval
* ...: other potential columns (as desired, not needed)

# Raster/Grid Files

# Study Area Files

# Dictionary Files

# Lithology File