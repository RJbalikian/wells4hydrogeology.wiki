# Functions and Parameters
The following functions and parameters are used in the w4h.run() workflow. These are also independent functions that can be run by themselves.

For w4h.run(), parameters with a double asterisk (**) are required (though may have a default value, see [here](https://rjbalikian.github.io/wells4hydrogeology/core.html), parameters with a single asterisk (*) can be specified and will be used in w4h.run(), and parameters with a + sign next to them are read in using the outputs from functions run previously in w4h.run(). The order of the functions here generally follows the order of the w4h.run() workflow

# Workflow
## file_setup()
    w4h.file_setup(
        **well_data: str or pathlib.PurePath(),
        **metadata: str, pathlib.PurePath(), or None = None,
        *data_filename: str = '*ISGS_DOWNHOLE_DATA*.txt',
        *metadata_filename: str = '*ISGS_HEADER*.txt',
        *log_dir: str, pathlib.PurePath(), or None = None,
        )

## read_raw_txt()
    w4h.read_raw_txt(
        +data_filepath, 
        +metadata_filepath, 
        *data_cols=None, 
        *metadata_cols=None, 
        *xcol='LONGITUDE', 
        *ycol='LATITUDE', 
        *id_col='API_NUMBER', 
        *encoding='latin-1'
        )

## define_dtypes()
    w4h.define_dtypes(
        *undefined_df: pd.DataFrame,
        *datatypes: dict, str, pathlib.PurePath, or None = None
        )
NOTE: define_dtypes() is repeated for both the well_data and well_metadata file, so this should be one file or dictionary containing datatypes for both datasets

## read_study_area()
    w4h.read_study_area(
        *study_area_path: str or pathlib.Path
        *study_area_crs: str = 'EPSG:4269',
        )