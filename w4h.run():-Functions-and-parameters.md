# Introduction
w4h.run() is the fastest way to utilize the codes, algorithms and resources in the w4h package. This will run a predefined set of code to carry out the basic analysis needed to go from input files to n-layer outputs of hydrogeologic data. To see what exactly is going on "under the hood", it is recommended to run with `verbose=True` as one of the parameters. The exact functions are also listed out on this page, beginning with the [Workflow](#workflow) section.

The following functions and parameters are used in the w4h.run() workflow. These are also independent functions that can be run by themselves.

For w4h.run(), parameters with an asterisk (*) are required (see [here](https://rjbalikian.github.io/wells4hydrogeology/core.html) for more details), parameters with no asterisk can optionally be specified and will be used in w4h.run() if specified. Parameters with a plus sign (+) next to them are read in using the outputs from functions run previously in w4h.run(). The order of the functions here generally follows the order of the w4h.run() workflow

# Parameters
w4h.run() uses all the parameters of the functions along the way. Many of these are outputs from previous functions, so should not be re-specified. Below are the parameters that can be set, their default values, and a short explanation comment. These may also be shown in the individual functions shown in the [Workflow](#workflow) section.
```python
output = w4h.run(
        well_data, #Only three required inputs
        surf_elev_grid,
        bedrock_elev_grid,
        model_grid=None,
        metadata=None, #None indicates either that it is not used, or if well_data is a directory, may be file in dir specified by metadata_filename
        study_area=studyArea, 
        lith_dict=lithDict,
        lith_dict_start=startLithDict,
        lith_dict_wildcard=wildcardLithDict,
        target_dict=targetDict,
        layers=9, #Number of layers to use in output model
        verbose=True, #Verbose also makes some plots plot
        log=False, #Sends parameters and inputs to log file for keeping track of inputs with multiple runs
        method='linear' #By default, if not specified, uses neareast neighbor
        data_filename='*ISGS_DOWNHOLE_DATA*.txt', #Pattern of the filename of well_data file, if directory used for well_data
        metadata_filename='*ISGS_HEADER*.txt',#Pattern of the filename of metadata file, if directory used for well_data
        log_dir=None, #Directory in which to place the log file. If None, default to export_dir directory (which defaults to input directory if not specified)
        data_cols=None, #Column Names to use when reading in well_data (list of strings)
        metadata_cols=None, #Column Names to use when reading in metadata (list of strings), if applicable
        well_key='API_NUMBER', #Column name of unique well identifier, throughout data (well_data, metadata, control points, etc.), if applicable
        xcol='LONGITUDE',#Column name containing x coordinates of wells, throughout data (well_data, metadata, control points, etc.), if applicable
        ycol='LATITUDE',#Column name containing y coordinates of wells, throughout data (well_data, metadata, control points, etc.), if applicable
        zcol='ELEVATION',#Column name containing z coordinates of wells, throughout data (well_data, metadata, control points, etc.), if applicable
        top_col='TOP', #Column name containing depth (or elevation, not yet supported) of top of well interval being described
        bottom_col='BOTTOM', #Column name containing depth (or elevation, not yet supported) of bottom of well interval being described
        depth_type='depth', #Type of depth used for top_col/bottom_col (either 'depth' or 'elevation', but currently only 'depth' supported)
        encoding='latin-1', #Encoding of input file
        study_area_crs='EPSG:4269', #Can be whatever, this is what the study area will be projected to after it is read in (needs CRS to read in)
        no_data_val_grid=0, #No Data value to use for gridded datasets
        no_data_val_table='', #No data value for tables. np.nan will replace this value to make cleaning data easier.
        use_service=False, #currently, only partially supports wms (almost wcs) and needs other inputs if used, for reading surface elevation from service
        grid_crs=None, #If grid_crs='ISWS', can be used to specify that the ISWS Lambert crs is being used (which is included in package). Otherwise/additionally, is used to project any input grids to specified CRS
        df_control=None, #(Geo)DataFrame or string/pathlib filepath to file containing control points
        controlpoints_crs='EPSG:4269', #Input CRS of control points
        description_col='FORMATION', #Name of column containing geologic descriptions. Must be the same for all applicable files (e.g., well_data, dictionaries, control points)
        input_coords_crs='EPSG:4269', #CRS of input coordinates for use when converting columns in Dataframe to geometry's in GeoDataFrame
        use_z=False, #Whether to include the z coordinate in the GeoDataFrame geometry column
        spec_glob_pattern='*SearchTerms-Specific*', #Only used if lith_dict is directory, then uses this to search for dictionary with exact matches
        start_glob_pattern='*SearchTerms-Start*', #Only used if lith_dict_start is directory, then uses this to search for dictionary with starting susbtring matches
        wildcard_glob_pattern='*SearchTerms-Wildcard*', #Only used if lith_dict_wildcard is directory, then uses this to search for dictionary with wildcard susbtring matches
        id_col='ID', #Name of index column in dictionary files, to help with indexing (not necessary)
        search_col='DESCRIPTION', #Column name to use as dictionary terms for matching, should be the same for all dictionaries and the content of the column is used to match description_col defined above. Will be renamed to "DESCRIPTION" after reading in
        definition_col='LITHOLOGY',#Column name to use as dictionary terms for their lithology, should be the same for all dictionaries and the content of the column is used to match description_col defined above. Will be renamed to "LITHOLOGY" after reading in
        class_flag_col='CLASS_FLAG', #Name of column containing classification flag for use when matching terms, if applicable
        rem_extra_cols=True, #Removes extra columns from dictionary files that aren't needed
        terms_col='DESCRIPTION', #Column name to use as dictionary terms for matching, should be the same for all dictionaries and the content of the column is used to match description_col defined above.
        thresh=550, #Depth threshold to define all depths greater than this value as bedrock
        use_cols=None, #Which columns to keep when reading the file with lithology/taget (list of string column names)
        return_all=False, #Whether to return a dataframe containing all the input information, or just one with the vital information
        export_dir=None, #Directory to save output files. If None, will export files to same directory as well_data
        outfile_prefix='',#Prefix to use for output csv files for data from each layer
        method='nearest', #Interpolotion method to use, from scipy.interpolate. See API Documentation for options
        return_type='dataarray', #In layer_interp(), whether to return an xarray.DataArray or xarray.Dataset Should be either 'dataaray' or 'da' (for xarray.DataArray) or 'dataset' or 'ds'for xarray.Dataset.
        )
```


# Workflow

## Read Data Inputs
#### file_setup()
file_setup() takes the inputs for the data files, checks the filepaths, and can get the most recent version of a file if multiple are located in a directory (if directory is specified)

    w4h.file_setup(
       *well_data: str or pathlib.PurePath(),
       *metadata: str, pathlib.PurePath(), or None = None,
        data_filename: str = '*ISGS_DOWNHOLE_DATA*.txt',
        metadata_filename: str = '*ISGS_HEADER*.txt',
        log_dir: str, pathlib.PurePath(), or None = None,
        )

#### read_raw_txt()
read_raw_txt() uses the filepaths specified as inputs and checked using file_setup() to read in the files as pandas DataFrames.

    w4h.read_raw_txt(
       +data_filepath, 
       +metadata_filepath, 
        data_cols=None, 
        metadata_cols=None, 
        xcol='LONGITUDE', 
        ycol='LATITUDE', 
        id_col='API_NUMBER', 
        encoding='latin-1'
        )

#### define_dtypes()
define_dtypes() defines the datatypes of a dataframe, especially with file-indicated dtypes (but also with a dict specifying filetypes: {col:np.dtype})

    w4h.define_dtypes(
      +*undefined_df: pd.DataFrame,
        datatypes: dict, str, pathlib.PurePath, or None = None,
        ...
        )
    
> NOTE: define_dtypes() is repeated for both the well_data and well_metadata file, so this should be one file or dictionary containing datatypes for both datasets

#### read_study_area()
read_study_area() reads a study area geospatial file into a geopandas geodataframe.

    w4h.read_study_area(
        study_area_path: str or pathlib.Path
        study_area_crs: str = 'EPSG:4269',
        ...
        )

#### read_grid()
read_grid() reads a raster file into xarray using rioxarray/rasterio. For the model grid, other specifications can be made as well, for example, to manually create a grid.

    w4h.read_grid(
       *grid_path: None,
        grid_type: str = 'model',
        no_data_val: int = 0,
        use_service: {False, 'wms', 'wcs'}
       +study_area: Any | None = None,
        study_area_crs: Any | None = None,
        grid_crs: Any | None = None,
        ...,
        **kwargs: read_model_grid() kwargs
        )
> NOTE: read_grid() is used for the model grid, surface elevation, and bedrock elevation

#### coords2geometry()
coords2geometry() creates a geometry column for a geopandas.GeoDataFrame  in the specified coordinate reference system from a pandas.DataFrame with xy coordinates.

    w4h.coords2geometry(    
       +df_no_geometry: pandas.DataFrame = metadata or well_data,
        xcol: str = 'LONGITUDE',
        ycol: str = 'LATITUDE',
        zcol: str = 'ELEV_FT',
        input_coords_crs: str = 'EPSG:4269',
        use_z: bool = False
        ...
        )
#### clip_gdf2study_area()
clip_gdf2study_area() clips a geopandas.GeoDataFrame to only include features within study area.

    w4h.clip_gdf2study_area(
       +study_area: Any,
       +gdf: Any,
        input_coords_crs: str = 'EPSG:4269',
        ...
        )
    
## Clean Data
#### remove_nonlocated()
remove_nonlocated() is a function to remove wells and well intervals where there is no location information.

    w4h.remove_nonlocated(
       +df: Any,
       +metadata_df: Any,
       ...
        )
    
#### remove_no_topo()
remove_no_topo() removes wells that do not have topography data (topography is needed for layer selection later). This function is intended to be run on the metadata dataframe (or whichever dataframe has elevations) after elevations been added.

    w4h.remove_no_topo(
        +df: Any,
        zcol: str = 'ELEV_FT',
        no_data_val: str = '',
        ...
        )

#### remove_no_depth()
remove_no_depth() removes well intervals with no depth/elevation information.

    w4h.remove_no_depth(
       +df: Any,
        top_col: str = 'TOP',
        bottom_col: str = 'BOTTOM',
        no_data_val: str = '',
        ...
        )

#### remove_bad_depth()
remove_bad_depth() removes all records in the DataFrame with well interpretations where the depth information is bad (i.e., where the bottom of the record is neerer to the surface than the top)

    w4h.remove_bad_depth(
       +df: Any,
        top_col: str = 'TOP',
        bottom_col: str = 'BOTTOM',
        depth_type: str = 'depth',
        ...
        )
    
#### remove_no_formation()
remove_no_formation() removes all records in the DataFrame containing the well descriptions where no description is actually given.

    w4h.remove_no_formation(
       +df: Any,
        description_col: str = 'FORMATION',
        no_data_val: str = '',
        ...
        )

## Classify Data
#### get_search_terms()
get_search_terms() checks and gets the filepaths of the dictionary file(s) with classification terms for classifying well intervals later

    w4h.get_search_terms(
       *spec_path: str = str(repoDir) + '/resources/',
        spec_glob_pattern: str = '*SearchTerms-Specific*',
        start_path: Any | None = None,
        start_glob_pattern: str = '*SearchTerms-Start*',
        wildcard_path: Any | None = None,
        wildcard_glob_pattern: str = '*SearchTerms-Wildcard',
        ...
        )

#### read_dictionary_terms()
read_dictionary_terms() is a function to read dictionary terms from a filepath specified in get_search_terms() as a pandas.DataFrame

    w4h.read_dictionary_terms(
       +dict_file: Any,
        id_col: str = 'ID',
        search_col: str = 'DESCRIPTION',
        definition_col: str = 'LITHOLOGY',
        class_flag_col: str = 'CLASS_FLAG',
        dictionary_type: {None, 'exact', 'start', 'wildcard'},
        class_flag: int = 6,
        rem_extra_cols: bool = True,
        ...
        )
    
> NOTE: w4h.read_dictionary_terms() is run three times:
> - once for exact terms,
> - once for starting terms, and
> - once for wildcard terms

#### specific_define()
specific_define() classifies terms that have been specifically defined as exact matches in the terms_df DataFrame.

    w4h.specific_define(
        +df: Any,
        +terms_df: Any,
        description_col: str = 'FORMATION',
        terms_col: str = 'DESCRIPTION',
        ...
        )

#### start_define()
start_define() classifies descriptions where a substring of variable length that begins an interval description is matched against a predefined substring.
split_defined() and remerge_data() are used to split the main dataframe into those intervals that have been combined and those that have not (start_define() is performed on the latter), 
then re-merges the data back together using remerge_data()

    w4h.split_defined(+df: Any, classification_col: str = 'CLASS_FLAG', ...)
    w4h.start_define(
       +df: Any,
       +terms_df: Any,
        description_col: str = 'FORMATION',
        terms_col: str = 'DESCRIPTION',
        ...
        )
    w4h.remerge_data(+classifieddf: Any, +searchdf: Any)

#### wildcard_define()
wildcard_define() classifies descriptions where a substring of variable length *anywhere* in an interval description is matched against a predefined substring.
split_defined() and remerge_data() are used to split the main dataframe into those intervals that have been combined and those that have not (wildcard_define() is performed on the latter), 
then re-merges the data back together using remerge_data()

    w4h.split_defined(+df: Any, classification_col: str = 'CLASS_FLAG', ...)
    w4h.wildcard_define(
       +df: Any,
       +terms_df: Any,
        description_col: str = 'FORMATION',
        terms_col: str = 'DESCRIPTION',
        ...
        )
    w4h.remerge_data(+classifieddf: Any, +searchdf: Any)

#### depth_define()
depth_define() defines all intervals as bedrock that are lower than the depth or elevation defined by the parameter *thresh*
split_defined() and remerge_data() are used to split the main dataframe into those intervals that have been combined and those that have not (wildcard_define() is performed on the latter), 
then re-merges the data back together using remerge_data()

    w4h.split_defined(+df: Any, classification_col: str = 'CLASS_FLAG', ...)
    w4h.depth_define(
       +dfIN: Any,
        top_col: str = 'TOP',
        thresh: float = 550,
        ...
        )
    w4h.remerge_data(+classifieddf: Any, +searchdf: Any)

#### fill_unclassified()
fill_unclassified() fills empty rows in 'CLASS_FLAG' column (i.e., unclassified rows) with np.nan

    w4h.fill_unclassified(
       +df: Any,
        classification_col: str = 'CLASS_FLAG'
        )

#### read_lithologies()
read_lithologies() reads a lithology file into a pandas dataframe

    w4h.read_lithologies(
       *lith_file: Any | None = None,
        interp_col: str = 'LITHOLOGY',
        target_col: str = 'CODE',
        use_cols: Any | None = None,
        ...
        )

#### merge_lithologies()
merge_lithologies() merges lithologies and target booleans based on previous classifications

    w4h.merge_lithologies(
       +df: Any,
       +targinterps_df: Any,
        target_col: str = 'TARGET',
        target_class: str = 'bool'
        )

## Raster Analysis
#### align_raster()
align_rasters() reprojects two rasters and aligns their pixels with a model grid

    w4h.align_rasters(
       +grids_unaligned: Any,
       +modelgrid: Any,
        no_data_val: int = 0,
        ...
        )

#### get_drift_thick()
get_drift_thick() finds the distance from surface to bedrock and then divides that distance by the specified number of layers to geta model layer thickness.

    w4h.get_drift_thick(
       +surface: Any,
       +bedrock: Any,
       *layers: int = 9,
        plot: bool = False,
        ...
        )

#### sample_raster_points()
sample_raster_points() samples raster values in xarray to points from a geopandas geodataframe.

    w4h.sample_raster_points(
       +raster: Any,
       +points_df: Any,
        xcol: str = 'LONGITUDE',
        ycol: str = 'LATITUDE',
        new_col: str = 'SAMPLED',
        ...
        )
    
> NOTE: sample_raster_points() is run 4 times to sample the following grids at each well location:
> - The bedrock grid
> - The surface grid
> - The derived drift thickness grid
> - The derived layer thigkness grid

## Model Layer Calculations
#### get_layer_depths()
get_layer_depths() calculates depths and elevations of each model layer at each well based on surface elevation, bedrock elevation, and number of layers/layer thickness

    w4h.get_layer_depths(
       +well_metadata: Any,
        no_layers: int = 9,
        ...
        ) 

#### layer_target_thick()
layer_target_thick calculates the thickness of the target material in each layer at each well point. **This function does the core calculation at the heart of the entire process!**

    w4h.layer_target_thick(
       +df: Any,
        layers: int = 9,
        export_dir: Any | None = None,
        return_all: bool = False,
        outfile_prefix: str = '',
        depth_top_col: str = 'TOP',
        depth_bot_col: str = 'BOTTOM',
        ...
        )

#### layer_interp()
layer_interp() interpolates layer thickness results across the entire well field/study area, going from points to grid data. Uses the scipy.interpolate module.

    w4h.layer_interp(
       +points: Any,
       +grid: xr.DataArray or xr.DataSet,
        layers: Any | None = None,
        method: str = 'nearest',
        return_type: str = 'dataarray',
        export_dir: Any | None = None,
       +targetcol: str = 'TARG_THICK_PER',
       +lyrcol: str = 'LAYER',
        xcol: Any | None = None,
        ycol: Any | None = None,
        xcoord: str = 'x',
        ycoord: str = 'y',
        ...,
        **kwargs: scipy.interpolate kwargs determined by method argument
        )

#### export_grids()
export_grids() exports all grids (interpolated layer thickness, surface, bedrock, drift thickness, layer thickness) in specified format to specified location.

    w4h.export_grids(
       +grid_data: Any,
        out_path: Any,
        file_id: str = '',
        filetype: str = 'tif',
        variable_sep: bool = True,
        date_stamp: bool = True,
        ...
        )

> NOTE: the w4h.run() function returns a tuple (point_data, grid_data)